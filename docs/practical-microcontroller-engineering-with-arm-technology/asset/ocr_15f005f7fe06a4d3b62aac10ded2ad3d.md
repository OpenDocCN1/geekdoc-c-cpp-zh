| API Function | Description |
| --- | --- |
| void IntEnable(uint32_t ui32Interrupt) | Enable an interrupt |
| void IntDisable(uint32_t ui32Interrupt) | Disable an interrupt |
| uint32_t IntIsEnabled(uint32_t ui32Interrupt) | Check if an interrupt has been enabled. Returning a nonzero indicates that the interrupt is enabled |
| bool IntMasterEnable(uint32_t ui32Interrupt) | Enable processor to receive any interrupt. Returning a True means that all interrupts are enabled |
| bool IntMasterDisable(uint32_t ui32Interrupt) | Prevent processor from receiving any interrupt. Returning a True means that all interrupts are disabled |
| void IntPendClear(uint32_t ui32Interrupt) | Clear a specified pending interrupt |
| void IntPendSet(uint32_t ui32Interrupt) | Set a specified pending interrupt |
| uint32_t IntPriorityGet(uint32_t ui32Interrupt) | Get the priority level for a specified interrupt |
| void IntPrioritySet(uint32_t ui32Interrupt, uint8_t ui8Priority) | Set the priority level for a specified interrupt |
| void IntPriorityMaskSet(uint32_t ui32PriorityMask) | Set the current priority masking level |
| void IntRegister(uint32_t ui32Interrupt, void (*pfnHandler)(void)) | Register an interrupt handler |
| void IntTrigger(uint32_t ui32Interrupt) | Trigger a specified interrupt |

the interrupt handler when an interrupt handler is statically configured. Similarly, the API function IntRegister() must be applied to enable the processor to response to the interrupt when the interrupt is dynamically configured.

The so-called static configuration is to modify the handler's name before the project can be compiled. This modification includes the editing or changing of the interrupt handler's name in both the system startup file, such as Startup_TM4C123.s, and the user's program, and both names must be identical.

The so-called dynamic configuration is to change the handler's name after the user's project runs. The API function IntRegister() is used to enable this changing to be acknowledged by the processor, and furthermore it can be accepted and responded.

Each interrupt can be locally enabled or disabled by using the IntEnable() and IntDisable() API function. However, to allow the processor to know and respond to each interrupt, two special registers, PRIMASK and BASEPRI, must be globally configured by using another pair of API functions, IntMasterEnable() and IntMasterDisable(), to enable or disable the CPU to respond to each interrupt.

Let's have a closer look at these NVIC API functions.

+   • The enable state of each interrupt source can be checked by using the API function IntIsEnabled(). This function returns a nonzero value if the tested interrupt source has been enabled.
+   • Each interrupt source can be set up with a certain priority with an IntPrioritySet() API function. In TM4C123GH6PM MCU system, only the upper 3 bits for each 8-bit segment is used to configure the priority levels for all interrupts. The smaller the priority number, the higher the priority level is. Priority 0 is the highest and priority 7 is the lowest level.
+   • The priority level setup for each interrupt source can be retrieved back by using the API function IntPriorityGet(). A -1 would be retrieved if the checked interrupt is not existed.
+   • Each interrupt source can be dynamically configured via the API function IntRegister(). This means that an interrupt handler can be modified when the project runs. The function