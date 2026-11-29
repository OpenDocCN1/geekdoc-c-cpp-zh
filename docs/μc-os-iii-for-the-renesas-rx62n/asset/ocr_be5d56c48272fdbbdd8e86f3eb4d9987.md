+   - I9-2(4) Do not re-enable interrupts at this point since another interrupt could make µC/OS-III calls, forcing a context switch to a higher-priority task. This means that the above ISR would complete, but at a much later time.
+   - I9-2(5) Now take care of the interrupting device in assembly language or call a C function, if necessary.
+   - I9-2(6) Once finished, simply restore the saved CPU registers.
+   - I9-2(7) Perform a return from interrupt to resume the interrupted task.

Short ISRs, as described above, should be the exception and not the rule since µC/OS-III has no way of knowing when these ISRs occur.

# # 9-4 ALL INTERRUPTS VECTOR TO A COMMON LOCATION

Even though an interrupt controller is present in most designs, some CPUs still vector to a common interrupt handler, and an ISR queries the interrupt controller to determine the source of the interrupt. At first glance, this might seem silly since most interrupt controllers are able to force the CPU to jump directly to the proper interrupt handler. It turns out, however, that for µC/OS-III, it is easier to have the interrupt controller to a single ISR handler than to vector to a unique ISR handler for each source. Listing 9-3 describes the sequence of events to be performed when the interrupt controller forces the CPU to vector to a single location.

```
An interrupt occurs;                                          (1)
The CPU vectors to a common location;                       (2)
The ISR code performs the "ISR prologue"                    (3)
The C handler code performing the following:                (4)
   while (there are still interrupts to process) {          (5)
      Get vector address from interrupt controller;
      Call interrupt handler;
   }
The "ISR epilogue" is executed;                             (6)
```

Listing 9-3 Single interrupt vector for all interrupts