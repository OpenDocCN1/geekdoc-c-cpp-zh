+   2. Instructions that can be executed only in kernel mode are called kernel privileged or protected instructions to distinguish them from the user mode instructions. For example, I/O instructions are privileged. So, if an application program executes in user mode, it cannot perform its own I/O. Instead, it must request the OS to perform I/O on its behalf.

+   3. The system may logically extend the mode bit to define areas memory to be used when the processor is in kernel mode versus user mode. If the mode bit is set to kernel mode, the process executing in the processor can access either the kernel or user partition of the memory. However, if user mode is set, the process can refer only the user memory space. We frequently refer to two classes of memory, user space and kernel space.

+   4. The parts of the OS critical to its correct operation execute in kernel mode, while other software (such as generic system software) and all application programs execute in user mode. This fundamental distinction is usually the most important distinction between the operating system and other system software.

+   5. The kernel code runs fast, but there is a large performance overhead in the actual call.

# THE TOP COMMAND

The top command is a very useful tool for quickly showing processes sorted by various criteria.

It is an interactive diagnostic tool that updates frequently and shows information about physical and virtual memory, CPU usage, load averages and your busy processes.

Here is simple syntax to run top command and to see the statistics of CPU utilization by different processes:

```
[amrood]$top
```

# THE NOHUP (NO HANGUP) COMMAND

All processes, except the at and batch requests, are killed when you log out. If you want a background process to continue running after you log out, you must use the nohup command to submit that background process. The nohup command's usage is shown below:

Example 1: $ nohup sort studname.dat > output. Stud&
15634

Now we can safely log out (without any hang-ups) without our process getting terminated on logging out. If all goes well with the sorting then our output would be ready in output. stud