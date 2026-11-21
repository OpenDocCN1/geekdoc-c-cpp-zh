# 14.03.02 OS_CPU.H, OS_ENTER_CRITICAL(), and OS_EXIT_CRITICAL()

# Listing 14.2 OS_CPU.H (Continued)

```
#define OS_CRITICAL_METHOD 2 (6)

#if OS_CRITICAL_METHOD == 1
#define OS_ENTER_CRITICAL() asm CLI (7)
#define OS_EXIT_CRITICAL() asm STI
#endif

#if OS_CRITICAL_METHOD == 2
#define OS_ENTER_CRITICAL() asm {PUSHF; CLI} (8)
#define OS_EXIT_CRITICAL() asm POPF
#endif

#if OS_CRITICAL_METHOD == 3
#define OS_ENTER_CRITICAL() (cpu_sr = OSCPUSaveSR()) (9)
#define OS_EXIT_CRITICAL() (OSCPURestoreSR(cpu_sr))
#endif

#if OS_CRITICAL_METHOD == 3 (10)
OS_CPU_SR OSCPUSaveSR(void);
void OSCPURestoreSR(OS_CPU_SR cpu_sr);
#endif
```

L14.2(6) µC/OS-II, as with all real-time kernels, needs to disable interrupts in order to access critical sections of code and re-enable interrupts when done. Because the Borland compiler supports in-line assembly language, it's quite easy to specify the instructions to disable and enable interrupts. µC/OS-II defines two macros to disable and enable interrupts: OS_ENTER_CRITICAL() and OS_EXIT_CRITICAL(), respectively. I actually allow you to use one of three methods for disabling and enabling interrupts. For this port, the preferred one is the second method because it's directly supported by the compiler.

OS_CRITICAL_METHOD == 1

L14.2(7) The first and simplest way to implement these two macros is to invoke the processor instruction to disable interrupts (CLI) for OS_ENTER_CRITICAL() and to enable interrupts (STI) for OS_EXIT_CRITICAL().

OS_CRITICAL_METHOD == 2

L14.2(8) The second way to implement OS_ENTER_CRITICAL() is to save the interrupt-disable status onto the stack and then disable interrupts. This action is accomplished on the 80x86 by executing the PUSHF instruction, followed by the CLI instruction. OS_EXIT_CRITICAL() simply needs to execute a POPF instruction to restore the original contents of the processor's SW register.

OS_CRITICAL_METHOD == 3