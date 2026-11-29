
and the number of memory regions that can be defined is relatively small.
The size and complexity of an MMU make it unsuited for use in relatively small memory-constrained embedded systems. For such resource-constrained systems, an MPU can provide mechanisms for enhancing application security.

An MPU can only be configured by code running at a privileged level. Regions are defined by specifying their starting addresses and sizes. A fault is generated when a memory access that violates permissions is attempted. The key settings (flags) are as follows:

- AP (Access Privilege) – To specify whether privileged level is required for access
- XN (Execute Never) – To specify the instructions cannot be fetched and executed
- TEX (Type Extension) – Specifies the type of memory

When thread context switching occurs, the operating system (which is running at privileged level) reprograms the MPU as necessary.

## User syscalls

Zephyr provides a set of system call APIs that can be used by user mode threads to call kernel services, pass arguments as part of the call, and obtain return values from the service. This is analogous to using system calls in Linux user applications to access kernel services such as file systems, input devices, and networking devices. The details, however, are not exactly the same. An example showing the use of such system calls will be explored in a later section. Although not entirely straightforward, it is possible to design and implement new custom Zephyr system calls.

## Zephyr RTOS Thread Priorities

Although thread priorities are conceptually similar in preemptive multitasking operating systems, the API and implementation details do vary, and when developing Zephyr applications, it is important to be familiar with the way thread priorities are defined and handled.

Thread priority is an integer value and can be either negative or non-negative. Numerically lower priorities take precedence over numerically higher values; for example, the scheduler will treat thread A having a priority of 4 as having a higher priority than thread B having a priority of 7. Similarly, thread C of priority -2 will have a higher priority than both thread A and thread B.

Additionally, the Zephyr scheduler distinguishes between two classes of threads, based on thread priority. A cooperative thread has a negative priority value, and once it becomes the current thread, a cooperative thread remains the current thread until it performs some action that makes it unready. A preemptible thread has a non-negative priority value.

Once it becomes the current thread, a preemptible thread may be supplanted at any time if a cooperative thread, or a preemptible thread of higher or equal priority, becomes ready to run.

The initial priority value of a thread can, later, be altered up or down after the thread has been started. This means that it is possible for a preemptible thread to become a cooperative thread, and vice versa, by changing that thread's priority. Whether to make use of cooperative multithreading in an application or not is a design decision.

The Zephyr documentation suggests using cooperative threads for device drivers and other performance-critical work and also using cooperative threads to implement mutual exclusion without the need for a kernel object, such as a mutex. Preemptive threads can be used to give priority to time-sensitive processing over less time-sensitive processing [5].

The Zephyr kernel supports a virtually unlimited number of thread priority levels. Limits can be placed on priority levels via the configuration options CONFIG_NUM_COOP_PRIORITIES and CONFIG_NUM_PREEMPT_PRIORITIES, which specify the number of priority levels for each class of thread. With these limits in place, the usable priority ranges will be (-CONFIG_NUM_COOP_PRIORITIES) to -1 for cooperative threads and 0 to (CONFIG_NUM_PREEMPT_PRIORITIES - 1) for preemptive threads as outlined in Figure 4-5.

![](img/d57cdf0231fa18401eb26c3ffefbcaf5_155_0.png)

### Figure 4-5. Priority ranges for cooperative and preemptive Zephyr threads

Zephyr threads may have various options associated with them, some of which may be processor architecture specific. Thread options are, essentially, bit fields corresponding to special thread handling requirements and are specified when the thread is spawned.

A thread that does not require any thread option has an option value of zero, and a thread can have multiple options by bitwise OR'ing the required option bits. A particularly significant option is K_ESSENTIAL, which tags a thread as an essential thread. Zephyr will treat the termination or aborting of an essential thread as a fatal system error.

The K_FP_REGS option is used to indicate that the thread uses the CPU's floating-point registers. If this option is set, the kernel will take additional steps to save and restore the contents of the floating-point registers when scheduling the thread, as opposed to the default behavior where the kernel does not attempt to save and restore the contents of floating-point registers when scheduling the thread. The K_USER option used when CONFIG_USERSPACE is enabled will result in a thread with reduced privileges, a user thread mode being created. Also, if CONFIG_USERSPACE is enabled, the K_INHERIT_PERMS option has the effect that a child thread will inherit all the kernel object permissions that the parent thread had, except for the parent thread object.

### Thread Custom Data

Thread custom data is a 32-bit custom data area, accessible only by the thread itself, which can be used by the application for any purpose it chooses. The default custom data value for a thread is zero. By default, thread custom data support is disabled. It is enabled with the configuration option CONFIG_THREAD_CUSTOM_DATA. The Zephyr API provides the k_thread_custom_data_set() and k_thread_custom_data_get() functions to write and read a thread custom data, respectively. A thread can only access its own custom data. Typically, thread custom data is used to allow a routine to access thread-specific information, by using the custom data as a pointer to a data structure owned by the thread.

It should be noted that custom data support is not available to ISRs because they operate within a single shared kernel interrupt handling context.

### Dropping Privileges

If CONFIG_USERSPACE is enabled, a thread running in supervisor mode can perform a one-way transition to user mode by using the k_thread_user_mode_enter() API function. This one-way operation will reset and zero the thread's stack memory and will mark that thread as non-essential.

### Thread Termination

A thread can terminate itself by returning from its entry point function. If CONFIG_USERSPACE is enabled, aborting a thread will, additionally, mark that thread and its stack objects as uninitialized so that they may be reused.

The following code-snippet pattern illustrates a typical scenario involving thread termination:

```c
void my_entry_point(int unused1, int unused2, int unused3) {
    while (true) {
        ...
        if (<some condition>) {
            return; /* thread terminates from mid-entry point function */
        }
        ...
    }
} /* thread terminates at end of entry point function */
```

### System Threads

The Zephyr RTOS startup process differs from the startup process of an RTOS such as FreeRTOS.

A FreeRTOS application starts executing in the same way as a non-RTOS bare metal application. Multitasking is started in FreeRTOS by calling the function vTaskStartScheduler(), which is commonly called in main().

Zephyr, on the other hand, spawns two threads when starting: a main thread and an idle thread. The main thread performs kernel initialization and then calls the application's main() function (if one is defined).

By default, the main thread uses the highest configured preemptible thread priority (i.e., 0). If the kernel is not configured to support preemptible threads, the main thread uses the lowest configured cooperative thread priority (i.e., -1).

In Zephyr RTOS, the main thread is an essential thread while it is performing kernel initialization or executing the application's main() function. A fatal system error will be raised if the main thread aborts. If main() is not defined, or if it executes and then performs a normal return, the main thread terminates normally and no error is raised.

The idle thread executes when there is no other work for the system to do. If possible, the idle thread should activate the board's power management support to save power. Otherwise, the idle thread simply performs a "do nothing" loop. The idle thread remains in existence as long as the system is running and never terminates. The idle thread always uses the lowest configured thread priority. If this makes it a cooperative thread, then the idle thread repeatedly yields the CPU to allow the other application threads to run when they need to. The idle thread is also an essential thread, and a fatal system error is raised if it aborts.

An application-supplied main() function begins executing once kernel initialization is complete. The kernel does not pass any arguments to the function. In other words, there are no argc and argv parameters for it.

The following code snippet illustrates a fairly typical implementation pattern for main().

```c
void main(void) {
 /* initialize a semaphore */
 ...
 /* register an ISR that gives the semaphore */
 ...
 /* monitor the semaphore forever */
 while (1) {
 /* wait for the semaphore to be given by the ISR */
```
