# PC_ElapsedStop()

```
INT16U PC_ElapsedStop(void)
```

PC_ElapsedStop() is used in conjunction with PC_ElapsedStart() to measure the execution time of some of your application code.

# Arguments

none

# Returned Values

The execution time of your code that was wrapped between PC_ElapsedStart() and PC_ElapsedStop() is returned in microseconds.

# Notes/Warnings

+   1. You must call PC_ElapsedInit() before you use either PC_ElapsedStart() or PC_ElapsedStop().
+   
+   2. This function is non-reentrant and cannot be called by multiple tasks without proper protection mechanisms (i.e., semaphores, locking the scheduler, etc.).
+   
+   3. The execution time of your code must be less than 54.93ms in order for the elapsed-time-measurement functions to work properly.

# Example

See PC_ElapsedStart(), page 542.