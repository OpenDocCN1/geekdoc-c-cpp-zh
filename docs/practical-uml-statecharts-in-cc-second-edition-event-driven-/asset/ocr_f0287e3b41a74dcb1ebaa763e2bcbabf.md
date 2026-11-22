+   (27,28) The prototypes for the functions `FPU_save()` and `FPU_restore()` are provided. These functions are defined in assembly.

+   (29) The `qk_port.h` header file must always include the QK platform-independent `qk.h` header file.

+   (30) The `qk_port.h` header file must always include the QK platform-independent `qf.h` header file.

# 10.5.4 Saving and Restoring FPU Context

The functions `FPU_save()` and `FPU_restore()`, declared in Listing 10.12/(27,28), are part of the QK port. They are defined in the assembly file `<qp>\<qpc>\ports\80x86\qk\<tccp1011\src\qk_fpu.asm`. Both these functions are just shells for executing the 80x87 machine instructions FSAVE and FRSTOR, respectively.

# 10.6 Testing the QK Port

As usual, I use the dining philosopher problem (DPP) application to test the port. For QK, I have extended the basic DPP application discussed in Chapter 9 to demonstrate and test the advanced QK features, such as the priority-ceiling mutex, thread-local storage for multiple reentrant libraries, and the extended context switch for the 80x87 FPU. The DPP application for QK is located in the directory `<qp>\<qpc>\examples\80x86\qk\<tccp1011\<dpp\`.

# 10.6.1 Asynchronous Preemption Demonstration

As it turns out, an interesting asynchronous preemption is not that easy to observe in the DPP application. By an interesting preemption, I mean a task asynchronously preempting another task, as opposed to simply a task asynchronously preempting the idle loop. Figure 10.9 illustrates why. The DPP application is mostly driven by the system clock tick interrupt (`ISR_tmr`), which posts the time events to the Philosopher active objects. Typically, the interrupts and state machines execute so quickly that all processing happens very close to the clock tick and the CPU goes quickly back to executing the QK idle loop. With the code executing so fast, the `ISR_tmr()` has no chance to actually preempt any QK task, just the idle loop. Consequently an asynchronous preemption cannot happen.