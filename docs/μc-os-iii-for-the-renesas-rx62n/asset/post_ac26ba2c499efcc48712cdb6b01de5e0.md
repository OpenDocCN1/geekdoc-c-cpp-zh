
If “global” interrupts (i.e., the switch in Figure 9-1) are disabled, the CPU will ignore requests from the interrupt controller, but they will be held pending by the interrupt controller until the CPU re-enables interrupts.

CPUs deal with interrupts using one of two models:

- 1 All interrupts vector to a single interrupt handler.
- 2 Each interrupt vectors directly to an interrupt handler.

Before discussing these two methods, it is important to understand how µC/OS-III handles CPU interrupts.

## 9-2 TYPICAL µC/OS-III INTERRUPT SERVICE ROUTINE (ISR)

µC/OS-III requires that an interrupt service routine be written in assembly language. However, if a C compiler supports in-line assembly language, the ISR code can be placed directly into a C source file. The pseudo-code for a typical ISR when using µC/OS-III is shown in Listing 9-1.

```
MyISR:
   Disable all interrupts;             (1)
   Save the CPU registers;             (2)
   OSIntNestingCtr++;                  (3)
   if (OSIntNestingCtr == 1) {         (4)
      OSTCBCurPtr->StkPtr = Current task’s CPU stack pointer register value; (5)
   }
   Clear interrupting device;          (6)
   Re-enable interrupts (optional);    (7)
   Call user ISR;                      (8)
   OSIntExit();                        (9)
   Restore the CPU registers;          (10)
   Return from interrupt;              (11)
```

Listing 9-1 ISRs under µC/OS-III (assembly language)

- I9-1(1) As mentioned above, an ISR is typically written in assembly language. MyISR corresponds to the name of the handler that will handle the interrupting device.

- I9-1(2) It is important that all interrupts are disabled before going any further. Some processors have interrupts disabled whenever an interrupt handler starts. Others require the user to explicitly disable interrupts as shown here. This step may be tricky if a processor supports different interrupt priority levels. However, there is always a way to solve the problem.

- I9-1(3) The first thing the interrupt handler must do is save the context of the CPU onto the interrupted task's stack. On some processors, this occurs automatically. However, on most processors it is important to know how to save the CPU registers onto the task's stack. Save the full "context" of the CPU, which may also include Floating-Point Unit (FPU) registers if the CPU used is equipped with an FPU.

Certain CPUs also automatically switch to a special stack just to process interrupts (i.e., an interrupt stack). This is generally beneficial as it avoids using up valuable task stack space. However, for µC/OS-III, the context of the interrupted task needs to be saved onto that task's stack.

If the processor does not have a dedicated stack pointer to handle ISRs then it is possible to implement one in software. Specifically, upon entering the ISR, simply save the current task stack, switch to a dedicated ISR stack, and when done with the ISR switch back to the task stack. Of course, this means that there is additional code to write, however the benefits are enormous since it is not necessary to allocate extra space on the task stacks to accommodate for worst case interrupt stack usage including interrupt nesting.

- I9-1(4) Next, either call OSIntEnter(), or simply increment the variable OSIntNestingCtr in assembly language. This is generally quite easy to do and is more efficient than calling OSIntEnter(). As its name implies, OSIntNestingCtr keeps track of the interrupt nesting level.

- I9-1(5) If this is the first nested interrupt, save the current value of the stack pointer of the interrupted task into its OS_TCB. The global pointer OSTCBCurPtr conveniently points to the interrupted task's OS_TCB. The very first field in OS_TCB is where the stack pointer needs to be saved. In other words, OSTCBCurPtr->StkPtr happens to be at offset 0 in the OS_TCB (this greatly simplifies assembly language).

- I9-1(6) At this point, clear the interrupting device so that it does not generate another interrupt until it is ready to do so. The user does not want the device to generate the same interrupt if re-enabling interrupts (refer to the next step). However, most people defer the clearing of the source and prefer to perform the action within the user ISR handler in “C.”

- I9-1(7) At this point, it is safe to re-enable interrupts if the developer wants to support nested interrupts. This step is optional.

- I9-1(8) At this point, further processing can be deferred to a C function called from assembly language. This is especially useful if there is a large amount of processing to do in the ISR handler. However, as a general rule, keep the ISRs as short as possible. In fact, it is best to simply signal or send a message to a task and let the task handle the details of servicing the interrupting device.

The ISR must call one of the following functions: OSSemPost(), OSTaskSemPost(), OSFlagPost(), OSQPost() or OSTaskQPost(). This is necessary since the ISR will notify a task, which will service the interrupting device. These are the only functions able to be called from an ISR and they are used to signal or send a message to a task. However, if the ISR does not need to call one of these functions, consider writing the ISR as a “Short Interrupt Service Routine,” as described in the next section.

- I9-1(9) When completing the ISR, the user must call OSIntExit() to tell µC/OS-III that the ISR has completed. OSIntExit() simply decrements OSIntNestingCtr and, if OSIntNestingCtr goes to 0, this indicates that the ISR will return to task-level code (instead of a previously interrupted ISR). µC/OS-III will need to determine whether there is a higher-priority task that needs to run because of one of the nested ISRs. In other words, the ISR might be signaled or sent a message to a higher-priority task waiting for this signal or message. In this case, µC/OS-III will context switch to this higher-priority task instead of returning to the interrupted task. In this latter case, OSIntExit() does not actually return, but takes a different path.

- I9-1(10) If the ISR signaled or sent a message to a lower-priority task than the interrupted task, OSIntExit() returns. This means that the interrupted task is still the highest-priority task to run and it is important to restore the previously saved registers.

- I9-1(11) The ISR performs a return from interrupts and so resumes the interrupted task.

NOTE: From this point on, (1) to (6) will be referred to as the ISR Prologue and (9) to (11) as the ISR Epilogue.

## 9-3 SHORT INTERRUPT SERVICE ROUTINE (ISR)

The above sequence assumes that the ISR signals or sends a message to a task. However, in many cases, the ISR may not need to notify a task and can simply perform all of its work within the ISR (assuming it can be done quickly). In this case, the ISR will appear as shown in Listing 9-2.

```
MyShortISR:                 (1)
  Save enough registers as needed by the ISR;   (2)
  Clear interrupting device;                    (3)
  DO NOT re-enable interrupts;                  (4)
  Call user ISR;                                (5)
  Restore the saved CPU registers;              (6)
  Return from interrupt;                        (7)
```

Listing 9-2 Short ISRs with µC/OS-III

- I9-2(1) As mentioned above, an ISR is typically written in assembly language. MyShortISR corresponds to the name of the handler that will handle the interrupting device.

- I9-2(2) Here, save sufficient registers as required to handle the ISR.

- I9-2(3) The user may want to clear the interrupting device to prevent it from generating the same interrupt once the ISR returns.

- I9-2(4) Do not re-enable interrupts at this point since another interrupt could make µC/OS-III calls, forcing a context switch to a higher-priority task. This means that the above ISR would complete, but at a much later time.

- I9-2(5) Now take care of the interrupting device in assembly language or call a C function, if necessary.

- I9-2(6) Once finished, simply restore the saved CPU registers.

- I9-2(7) Perform a return from interrupt to resume the interrupted task.

Short ISRs, as described above, should be the exception and not the rule since µC/OS-III has no way of knowing when these ISRs occur.

## 9-4 ALL INTERRUPTS VECTOR TO A COMMON LOCATION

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
