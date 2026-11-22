
- (7) The high-priority task naturally returns to the RTC scheduler invoked at step 2.

- (8) The scheduler checks once more for a higher-priority task to start, but it finds none. The RTC scheduler returns to the low-priority task

- (9) The low-priority task continues.

Obviously, the synchronous preemption is not limited to only one level. If the high-priority task posts or publishes events to a still higher-priority task in point 5 of Figure 10.1, the high-priority task will be synchronously preempted and the scenario will recursively repeat itself at a higher level of nesting.

Figure 10.2 illustrates the asynchronous preemption scenario caused by an interrupt.

![](img/7492738fd56bd2632c3f3134e0cf0873_522_0.png)

Figure 10.2: Asynchronous preemption by an interrupt and a high-priority task in an RTC kernel.

- (1) A low-priority task is executing and interrupts are unlocked.

- (2) An asynchronous event interrupts the processor. The interrupt immediately preempts any executing task.

- (3) The interrupt service routine (ISR) executes the RTC kernel-specific entry, which saves the priority of the interrupted task into a stack-based variable and raises the current priority of the RTC kernel to the ISR level (above any task).

The raising of the current priority informs the RTC kernel that it executes in the ISR context.

- (4) The ISR continues to perform some work and, among other things, posts or publishes an event to the high-priority task. Posting an event engages the RTC scheduler, which immediately returns because no task has a higher priority than the current priority.

- (5) The ISR continues and finally executes the RTC kernel-specific exit.

- (6) The RTC kernel-specific ISR exit sends the end-of-interrupt (EOI¹) instruction to the interrupt controller, restores the saved priority of the interrupted task into the current priority, and invokes the RTC scheduler.

- (7) Now the RTC scheduler detects that a high-priority task is ready to run, so it enables interrupts and calls the high-priority task. Note that the RTC scheduler does not return.

- (8) The high-priority task runs to completion, unless it also gets interrupted.

- (9) After completion, the high-priority task naturally returns to the scheduler, which now executes at a task priority level because the EOI instruction to the interrupt controller issued at step 5 lowered the hardware priority. Note that the system priority is at task level, even though the interrupt return hasn't been executed yet.

- (10) The original interrupt executes the interrupt return (IRET²) instruction. The IRET restores the context of the low-priority task, which has been asynchronously preempted all that time. Note that the interrupt return matches the interrupt preemption in step 2.

- (11) Finally, the low-priority task continues and eventually reaches completion.

It is important to point out that conceptually the interrupt handling ends in the RTC kernel-specific interrupt exit (5), even though the interrupt stack frame still remains on the stack and the IRET instruction has not been executed yet. The interrupt ends because the EOI instruction is issued to the interrupt controller. Before the EOI instruction, the interrupt controller allows only interrupts of higher priority than the

¹ The EOI instruction is understood here generically and denotes a specific machine instruction to stop prioritizing the current interrupt nesting level.

² The IRET instruction is understood here generically and denotes a specific machine instruction for returning from an interrupt.

currently serviced interrupt. After the EOI instruction followed by the call to the RTC scheduler, the interrupts get unlocked and the interrupt controller allows all interrupt levels, which is exactly the behavior expected at the task level.

> NOTE
> 
> Some processor architectures (e.g., ARM Cortex-M3) handle the EOI and the IRET instructions together, meaning that EOI cannot be issued independently from IRET. (Note that I treat the instructions EOI and IRET generically in this discussion.) In this case an extra dummy interrupt stack frame must be synthesized, so the EOI/IRET instruction will leave the original interrupt stack frame on the stack. However, such CPU architectures are actually rare, and most processors allow lowering the hardware interrupt priority level without issuing the IRET instruction.

Consequently, the asynchronous preemption is not limited to only one level. The high-priority task runs with interrupts unlocked (Figure 10.2(8)), so it too can be asynchronously preempted by an interrupt, including the same level interrupt as the low-priority task in step 2. If the interrupt posts or publishes events to a still higher-priority task, the high-priority task will be asynchronously preempted and the scenario will recursively repeat itself at a higher level of nesting.

## 10.2.4 Stack Utilization

Charting the stack utilization over time provides another, complementary view of the synchronous and asynchronous preemption scenarios depicted in Figures 10.1 and 10.2, respectively. To demonstrate the essential behavior, I ignore the irrelevant function calls and other unrelated stack activity.

Figure 10.3 illustrates the stack utilization across the synchronous preemption scenario. The timeline and labels used in Figure 10.3 are identical to those used in Figure 10.1 to allow you to easily correlate these two diagrams.

- (1) Initially, the stack pointer points to the low-priority task stack frame.

- (2) At some point during normal execution, a low-priority task posts or publishes an event to a high-priority task, which calls the RTC scheduler. A stack frame of the scheduler is pushed on the stack.

- (3) The scheduler detects that a high-priority task becomes ready to run, so it calls the high-priority task. A stack frame of the high-priority task is pushed on the stack.

![](img/7492738fd56bd2632c3f3134e0cf0873_525_0.png)

Figure 10.3: Stack utilization during the synchronous preemption scenario.

- (4) High-priority task executes and at some point posts an event to the low-priority task.

- (5) Event posting engages the RTC scheduler, so another scheduler stack frame is pushed on the stack. The scheduler does not find any higher-priority tasks ready to run, so it immediately returns.

- (6) The high-priority task runs to completion.

- (7) The high-priority task naturally returns to the RTC scheduler invoked at step 2, so the task's stack frame is popped off the stack.

- (8) The scheduler checks once more for a higher-priority task to start, but it finds none, so the RTC scheduler returns to the low-priority task popping off its stack frame.

- (9) The low-priority task continues.

Figure 10.4 illustrates the stack utilization during the asynchronous preemption scenario. The timeline and labels used in Figure 10.4 are identical to those used in Figure 10.2 to enable easy correlating of these two diagrams.

- (1) Initially, the stack pointer points to the low-priority task stack frame.

- (2) An asynchronous event interrupts the processor. The interrupt immediately preempts any executing task and the hardware arranges for pushing the interrupt stack frame onto the stack (zigzag arrow). The interrupt service routine (ISR) starts executing and possibly pushes some more context onto the stack (dashed up-arrow). The ISR stack frame is fully built.

![](img/7492738fd56bd2632c3f3134e0cf0873_526_0.png)

Figure 10.4: Stack utilization during the asynchronous preemption scenario.

- (3-5) The ISR runs to completion and executes the RTC kernel-specific exit, which sends the EOI command to the interrupt controller.

- (6) The RTC scheduler is called, which pushes its stack frame on the stack.

- (7) The scheduler detects that a high-priority task is ready to run, so it enables interrupts and calls the high-priority task. The call to high-priority task function pushes the task's stack frame on the stack.

- (8) The high-priority task runs to completion and returns to the scheduler. The return pops the task's function stack frame off the stack.

- (9) The scheduler resumes and checks for more high-priority tasks to execute but does not find any and returns popping its stack frame off the stack.

- (10) The ISR stack frame gets popped off the stack (the dashed down-arrow). Next the hardware executes the IRET instruction, which causes the interrupt stack frame to pop off the stack.

- (11) The interrupt return exposes the preempted low-priority stack, which is now resumed and continues to run.

As you can see, all context (both the interrupt and task contexts) are kept in a single stack. This forces the kernel to be nonblocking. The scheduler can never access
