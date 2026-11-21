# Figure 2.18 Message queue.

![](bbox=[0.155, 0.135, 0.825, 0.21])

Kernels typically provide these message queue services:

+   - Initialize the queue. The queue is always assumed to be empty after initialization.
+   - Deposit a message into the queue (POST).
+   - Wait for a message to be deposited into the queue (PEND).
+   - Get a message from a queue, if one is present, but do not suspend the caller if the queue is empty (ACCEPT). If the queue contains a message, the message is extracted from the queue.

# 2.25 Interrupts

An _interrupt_ is a hardware mechanism used to inform the CPU that an asynchronous event has occurred. When an interrupt is recognized, the CPU saves part (or all) of its context (i.e., registers) and jumps to a special subroutine, called an _interrupt service routine_ (ISR). The ISR processes the event, and, upon completion of the ISR, the program returns to

+   - the background for a foreground/background system,
+   - the interrupted task for a non-preemptive kernel, or
+   - the highest priority task ready to run for a preemptive kernel.

Interrupts allow a microprocessor to process events when they occur, which prevents the microprocessor from continuously _polling_ (looking at) an event to see if it has occurred. Microprocessors allow interrupts to be ignored and recognized through the use of two special instructions: _disable interrupts_ and _enable interrupts_, respectively. In a real-time environment, interrupts should be disabled as little as possible. Disabling interrupts affects interrupt latency (see Section 2.26, "Interrupt Latency") and can cause interrupts to be missed. Processors generally allow interrupts to be _nested_, which means that while servicing an interrupt, the processor recognizes and services other (more importantly) interrupts, as shown in Figure 2.19.

# 2.26 Interrupt Latency

Probably the most important specification of a real-time kernel is the amount of time interrupts are disabled. All real-time systems disable interrupts to manipulate critical sections of code and reenable interrupts when the critical sections have been executed. The longer interrupts are disabled, the higher the _interrupt latency_. Interrupt latency is given by Equation [2.2].

```
[2.2] Maximum amount of time interrupts are disabled
+ Time to start executing the first instruction in the ISR
```