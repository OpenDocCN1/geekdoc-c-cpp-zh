# A-6-1 BSP_TICK_A.SRC – OSTickISR()

The full code for the tick ISR is shown in Listing A-21. Other ISRs in the application can refer to this code as a template.

```
_OSTickISR:
  OS_ISR_ENTER                 ; Save processor registers on the stack & ... (1)
                               ; ... Notify uC/OS-III about ISR

  MOV.L  #_OSTimePick, R5      (2)
  JSR    R5

  OS_ISR_EXIT                  ; Notify uC/OS-III about end of ISR & ...
                               ; ... Restore processor registers from stack
```

Listing A-21 BSP_TICK_A.SRC – OSTickISR()

+   LA-21(1) The handler needs to save all the CPU registers onto the interrupted task's stack, and notify µC/OS-III about the ISR. This is done by the OS_ISR_ENTER macro.

+   LA-21(2) OSTickISR() then calls OSTimeTick(), which is a function provided by µC/OS-III to process system tick. The tick processing is actually performed in the µC/OS-III tick task (OSTickTask()), where OSTimeTick() simply signals that task.

+   LA-21(3) The handler must notify µC/OS-III about the end of the ISR. This allows µC/OS-III to switch to a higher priority task if the tick or other nested ISRs have made a more important task (than the interrupted task) ready to run. If the execution flow returns to the interrupted task, all CPU registers are restored prior to return from the interrupt.

# A-7 KERNEL AWARE VS. NON KERNEL AWARE INTERRUPTS

The tick interrupt is known as a kernel aware interrupt because it notifies a µC/OS-III task about the need to process a clock tick. The application may have other ISRs that need to signal tasks for further processing. These ISRs are called Kernel Aware ISRs because they need to work with µC/OS-III. OSTickISR() is an example of a Kernel Aware ISR and thus, all Kernel Aware ISRs should be modeled as the OSTickISR().