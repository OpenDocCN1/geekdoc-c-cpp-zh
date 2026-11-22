
## 9.4.3 System Integration

An important aspect of QF-based applications is their integration with the rest of the embedded real-time software, most notably with the device drivers and the I/O system.

Generally, this integration must be based on the event-driven paradigm. QF allows you to post or publish events from any piece of software, not necessarily from active objects. Therefore, if you write your own device drivers or have access to the device driver source code, you can use the QF facilities for creating and publishing or posting events directly.

You should view any device as a shared resource and, therefore, restrict its access to only one active object. This method is safest because it evades potential problems with reentrancy. As long as access is strictly limited to one active object, the RTC execution within the active object allows you to use nonreentrant code. Even if the code is protected by some mutual exclusion mechanism, as is often the case for commercial device drivers, limiting the access to one thread avoids priority inversions and nondeterminism caused by the mutual blocking of active objects.

Accessing a device from just one active object does not necessarily mean that you need a separate active object for every device. Often, you can use one active object to encapsulate many devices.

## 9.5 Summary

The internal implementation of the QF real-time framework uses a lot of low-level mechanisms such as critical sections, mutexes, and message queues. However, after the infrastructure for executing active objects is in place, the development of QF-based applications can proceed much easier and faster. The higher productivity comes from encapsulated active objects that can be programmed without the troublesome low-level mechanisms traditionally associated with multitasking programs. Yet, the application as a whole can still take full advantage of multithreading.

Developing a QP application involves defining signals and event classes, elaborating state machines of active objects, and deploying the application on a concrete platform. The high portability of QP software components enables you to develop large portions of the code on a different platform than the ultimate target.

Programming with active objects requires some discipline on the part of the programmer because sharing memory and resources is prohibited. The experience of many software developers has shown that it is possible to write efficient applications without breaking this rule. Moreover, the discipline actually helps create software products that are safer, more robust, and easier to test and maintain.

You can view event queues and event pools as the costs inherently associated with event-driven programming paradigm. These data structures, like execution stacks, trade some memory for programming convenience. You should start application development with oversized queues, pools, and stacks and shrink them only toward the end of product development. You can combine basic empirical and analytical techniques for minimizing the size of event queues and event pools.

When integrating the QP application with device drivers and other software components, you should avoid sharing any nonreentrant or mutex-protected code among active objects. The best strategy is to localize access to such code in a dedicated active object.

Active object-based applications tend to be much more resilient to change than traditional blocking tasks because active objects never block and thus are more responsive than blocked tasks. Also, the higher adaptability of event-driven systems is rooted in the separation of concerns of signaling events and state of the object. In particular, active objects use state machines instead of blocking to represent modes of operation and use event passing instead of unlocking to signal interesting occurrences.

The active object-based computing model has been around long enough for programmers to accumulate a rich body of experience about how to best develop such systems. For example, the Real-Time Object-Oriented Modeling (ROOM) method of Selic and colleagues [Selic+ 94] provides a comprehensive set of related development strategies, processes, techniques, and tools. Douglass [Douglass 99, 02, 06] presents unique state patterns, safety-related issues, plenty of examples, and software process applicable to real-time development.

## Preemptive Run-to-Completion Kernel

> Simplicity is the soul of efficiency.
> —R. Austin Freeman (in The Eye of Osiris)

In Section 6.3.8 of Chapter 6 I mentioned a perfect match between the active object computing model and a super-simple, run-to-completion (RTC) *preemptive* kernel. In this chapter I describe such a kernel, called QK, which is part of the QP event-driven platform and is tightly integrated with the QF real-time framework.

I begin this chapter by enumerating good and bad reasons for choosing a preemptive kernel in the first place. I then follow with an introduction to RTC kernels. Next I describe the implementation of the QK preemptive kernel and how it integrates with the QF real-time framework. I then move on to the advanced QK features, such as the priority-ceiling mutex, extended context switch to support various coprocessors (e.g., the 80x87 floating point coprocessor), and thread-local storage (e.g., used in the Newlib standard library). Finally, I describe how to port the QK kernel to various CPUs and compilers. As usual, I illustrate all the features by means of executable examples that you can actually run on any x86-based PC.

### 10.1 Reasons for Choosing a Preemptive Kernel

Before I go into the details of QK, let me make absolutely clear that preemptive multitasking opens up an entirely new dimension of complexity in the design and debugging of the application, to say the least. It's simply much easier to analyze and debug a program in which tasks cannot preempt each other at every instruction and instead can only yield to one other after each RTC step. Allowing task preemptions can lead to a variety of tricky problems, all ultimately rooted in resource sharing among tasks. You must be extremely careful because the resource sharing might be more camouflaged than you think. For example, without realizing it, you might be using some nonreentrant code from the standard libraries or other sources. Moreover, preemptive multitasking always costs more in terms of the stack usage (RAM) and CPU cycles for scheduling and context switching than does nonpreemptive scheduling, such as the “vanilla” cooperative kernel (see Section 7.11 in Chapter 7).

When you choose a preemptive kernel, such as QK or any other preemptive RTOS for that matter, I want you to do it for good reasons. Let me begin with the bad reasons for choosing a preemptive kernel. First, in active object computing model you don’t need a preemptive kernel for partitioning the problem. Though this is by far the most common rationale for choosing an RTOS in the traditional sequential programming model, it’s not a valid reason in a system of active objects. Active objects already divide the original problem, regardless of the underlying kernel or RTOS.

Second, you don’t need a preemptive kernel to implement efficient blocking because event-driven systems generally don’t block (see Chapter 6). Third, since event-driven systems don’t poll or block, the RTC steps tend to be naturally quite short. Therefore, chances are that you can achieve adequate task-level response with the simple nonpreemptive kernel (I discuss the execution profile of a nonpreemptive kernel in Section 7.11 in Chapter 7). Often you can easily improve the task-level response of the vanilla kernel by breaking up long RTC steps into short enough pieces by using the “Reminder” state pattern described in Chapter 5. And finally, you don’t need a preemptive kernel to take advantage of the low-power sleep modes of your MCU. As described in Section 7.11.1 in Chapter 7, the cooperative vanilla kernel allows you to use low-power sleep modes safely.

Having said all this, however, I must also say that a preemptive kernel can be a very powerful and an indispensable tool—for a specific class of problems. A preemptive kernel executes higher-priority tasks virtually independently of tasks of lower priority. When a high-priority task needs to run, it simply preempts right away any lower-priority task that might be currently running, so the low-priority processing becomes effectively transparent to all tasks of higher priority. Therefore, a preemptive, priority-based kernel decouples high-priority tasks from the low-priority tasks in the time domain. This unique ability is critical in control-type applications.
