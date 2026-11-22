Forgetting to re-start a timer. We might turn off a timer to re-load the timer register values or to read the counter in an interrupt service routine (ISR) and then forget to turn it on again before exiting from the ISR. In this case, the ISR would only execute once.

Forgetting to clear the interrupt flag. Certain interrupt are not cleared automatically when the ISR is called. For example, when using Timer 2 interrupts, the Timer 2 overflow flag TF2 is not cleared automatically when the ISR is serviced. We have to clear it in the ISR software. The same problem occurs if we forget to clear the RIx or the TIx flags when using the Serial Interrupt. In this case, the ISR keeps on being called repeatedly. Other devices may also exhibit this non-clearing flag situation and should therefore be taken care of when they are used.

# 4.6 RTOS pitfalls

The PaulOS_F020 co-operative RTOS is a robust and secure RTOSs which we have used extensively throughout the years with our students. This is mainly due to the fact that being a co-operative RTOS, the task changes occur when we want them since there cannot be any forced pre-emptive task changes. However there can still be hidden problems. We should take special care when handling global variables which are accessible to all the tasks. We have to make sure that these variables are allowed to be manipulated only when we want them to. Otherwise it might happen that a task starts with one value of a global variable, then it goes on to a wait state, and when it later on resumes to run, it might end up using the wrong value of the same variable simply because it was modified in the mean time by another task.

The same problem exists in the RTOS with register banks and tasks which use the same functions which are non re-entrant.

# 4.7 C Tips

+   - We should always try to keep functions (or tasks) as simple as possible.
+   - Use the correct required types for the variables; do not use int type if we really need byte or bit type. Naturally, the corresponding conversion character (%, %bu, %d etc) should then be used with 'printf' or 'scanf' commands.
+   - Use signed and unsigned types correctly.
+   - Use specified locations for storing pointers by using declarations such as:

```
char data * xdata str;    /* pointer stored in xdata, pointing to char stored in data */
int xdata * data numtab;  /* pointer stored in data, pointing to int stored in xdata */
long code * idata powtab; /* pointer stored in idata, pointing to long stored in code */
```