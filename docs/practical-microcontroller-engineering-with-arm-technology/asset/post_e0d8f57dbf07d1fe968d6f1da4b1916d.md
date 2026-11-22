
| API Function | Parameters | Description |
|---|---|---|
| void PWMDeadBandEnable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Dead, uint32_t ui32Rising, uint32_t ui32Falling) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to modify. ui32Dead is the PWM dead band generator. ui32Rising is the width of the rising edge of the dead band falling edge. ui32Falling | Enable the PWM dead band output and set the dead band delays. Set the dead bands for the specified PWM generator where the dead band delays are specified in PWM clock ticks. Note that the rising or falling edge of the generator's OUTA signal. Note that this function causes the coupling of OutA to OutA. |
| void PWMDeadBandDisable( uint32_t ui32Base, uint32_t ui32Gen) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to modify. ui32Gen is the PWM generator to use. PWM_GEN_2 or PWM_GEN_3. | Disable the PWM dead band output. This function disables the dead band mode for the specified PWM generator. This function decouples the OutA and OutB signals. |
| void PWMOutputInvert( uint32_t ui32Base, uint32_t ui32OutBits, bool bInvert) | ui32Base is the base address of the PWM module. ui32OutBits are the PWM outputs to be modified. This parameter must be the logical OR of any of PWM_OUT_0_BIT, PWM_OUT_1_BIT, PWM_OUT_2_BIT, PWM_OUT_3_BIT, PWM_OUT_4_BIT, PWM_OUT_5_BIT, PWM_OUT_6_BIT, or PWM_OUT_7_BIT. bInvert determines if the signal is inverted or passed through. | Select the inversion mode for PWM outputs. Select the inversion mode for the selected PWM outputs. The ui32OutBits parameter is the logical OR of any of the PWM_OUT_n_BIT values. If bInvert is true, then the selected outputs are inverted. If bInvert is false, then the specified outputs are passed through as is. |
| void PWMOutputState( uint32_t ui32Base, uint32_t ui32OutBits, bool bEnable) | ui32Base is the base address of the PWM module. ui32OutBits are the PWM outputs to be modified. This parameter must be the logical OR of any of PWM_OUT_0_BIT, PWM_OUT_1_BIT, PWM_OUT_2_BIT, PWM_OUT_3_BIT, PWM_OUT_4_BIT, PWM_OUT_5_BIT, PWM_OUT_6_BIT, or PWM_OUT_7_BIT. bEnable determines if the signal is enabled or disabled. | Enable or disable PWM outputs. Enable or disable the selected PWM outputs. The outputs are enabled by setting the corresponding bits in the ui32OutBits parameter. If bEnable is true, then the selected PWM outputs are enabled, or placed in the active state. If bEnable is false, then the selected outputs are disabled or placed in the inactive state. |
| void PWMOutputUpdateMode( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32PWMOutBits, uint32_t ui32Mode) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to modify. This parameter must be the logical OR of any of PWM_OUT_0_BIT, PWM_OUT_1_BIT, PWM_OUT_2_BIT, PWM_OUT_3_BIT, PWM_OUT_4_BIT, PWM_OUT_5_BIT, PWM_OUT_6_BIT, or PWM_OUT_7_BIT. ui32Mode specifies the enable update mode to use when enabling or disabling PWM outputs. | Set one of three possible update modes to enable or disable the requested PWM outputs. The ui32Mode parameter controls when changes are made via calls to PWMOutputState() take effect. PWM_OUTPUT_MODE_NO_SYNC, which enables changes to take effect immediately. PWM_OUTPUT_MODE_SYNC_LOCAL, which causes changes to take effect when the local PWM generator's count next reaches 0. PWM_OUTPUT_MODE_SYNC_GLOBAL, which causes changes to take effect when all PWM generators' count next reaches 0. |

- PWMGenIntTrigDisable(): Disable Interrupts for the Selected PWM Generator.
- PWMIntEnable(): Enable Generator and Fault Interrupts for a PWM Module.
- PWMIntDisable(): Disable Generator and Fault Interrupts for a PWM Module.

Table 7.38 shows the API functions used to control the PWM interrupts and faults.

The API function PWMGenIntRegister() is used to register an interrupt handler or an interrupt service routine (ISR) for a specified interrupt to enable the responded interrupt to be transferred into this handler to be processed. The third argument of this function pfnIntHandler is a pointer or the entry address of the handler to be called when the interrupt occurred.

To enable or unmask an interrupt created or triggered by a PWM generator, the API function PWMGenIntTrigEnable() should be used by setting related bits for the selected generators to enable a related PWM generator interrupt to be generated.

To enable any interrupt related to a PWM generator to occur or be triggered, the API function PWMIntEnable() must be executed to first enable the related PWM module to which the PWM generator belongs.

After an interrupt or a fault has been responded to and processed by the related handler, the API function PWMIntClear() must be executed to clear the processed interrupt by writing 1 to the corresponding bits on the interrupt status register to enable the other interrupt to be generated in the future.

Usually the generation and processing of a PWM-related interrupt procedure includes the following:

- 1. Call the PWMGenIntRegister() function to register the related interrupt handler.
- 2. Call the PWMGenIntTrigEnable() function to enable or unmask a PWM-related interrupt to be triggered or occurred.
- 3. Call the PWMIntEnable() function to enable the PWM module containing the related PWM generator that will generate an interrupt.
- 4. Transfer the responded interrupt to the related handler to be processed.
- 5. Call the PWMIntClear() function to clear the processed interrupt.

In the above 5 steps, step 4 is executed by the microcontroller.

An example project that uses the API functions provided by the TivaWare™ Peripheral Driver Library to interface a PWM module 1 generator 2 to drive a DC motor is reserved for the users as a lab project Lab7_4.

## 7.8 CHAPTER SUMMARY

This chapter is mainly concentrated on the ARM® Cortex®-M4 parallel I/O interfacing programming. Three parallel I/O ports programming projects are included in this chapter; they are:

- On-Board Keypads Interface Programming Project
- Analog-to-Digital Converter Programming Project
- PWM-Controlled DC and Step Motors Programming Project

All of these parallel I/O port programming are closely related to the GPIO Ports since most GPIO Ports provide multiple functions to interface to different peripheral devices in

### Table 7.38. API functions used to control the PWM interrupts and faults.

| API Function | Parameters | Description |
|---|---|---|
| void PWMGenIntRegister( uint32_t ui32Base, uint32_t ui32Gen, void (*pfnHandler)(void) ) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to register the interrupt handler for. This parameter must be one of PWM_GEN_0, PWM_GEN_1, PWM_GEN_2, or PWM_GEN_3. pfnHandler is a pointer to the function to be called when the PWM generator interrupt occurs. | Registers an interrupt handler for the specified PWM generator block. When an interrupt for the handler pfnHandler is called when an interrupt is detected for the specified PWM generator. The interrupt sources for the PWM generator interrupt interrupt in the interrupt controller. Individual interrupt sources and interrupt sources can be enabled with PWMIntEnable() and PWMGenIntTrigEnable(). |
| void PWMGenIntClear( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Ints ) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to query. This parameter must be one of PWM_GEN_0, PWM_GEN_1, PWM_GEN_2, or PWM_GEN_3. ui32Ints specifies the interrupts to be cleared. | Clears the specified interrupts for the specified PWM generator block. The specified interrupts for the PWM generator block are cleared. The interrupt status register for the specified PWM generator. The PWM_INT_CNT_ZERO, PWM_INT_CNT_LOAD, PWM_INT_TRN_CNT_AD, PWM_INT_CNT_AU, PWM_INT_CNT_BD, or PWM_TR_CNT_0. |
| void PWMGenIntTrigEnable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Trig ) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to have interrupts and triggers enabled. This parameter must be one of PWM_GEN_0, PWM_GEN_1, PWM_GEN_2, or PWM_GEN_3. ui32Trig specifies the interrupts and triggers to be enabled. | Unmasks interrupts and triggers for the specified PWM generator block. The specified interrupts and triggers for the PWM generator. The ui32Trig parameter is the logical OR of PWM_INT_CNT_ZERO, PWM_INT_CNT_LOAD, PWM_INT_TRN_CNT_AD, PWM_INT_CNT_AU, PWM_INT_CNT_BD, PWM_TR_CNT_0, PWM_TR_CNT_AU, PWM_TR_CNT_AD, PWM_TR_CNT_BU, or PWM_TR_CNT_BD. |
| void PWMGenIntTrigDisable( uint32_t ui32Base, uint32_t ui32Gen, uint32_t ui32Trig ) | ui32Base is the base address of the PWM module. ui32Gen is the PWM generator to have interrupts and triggers disabled. This parameter must be one of PWM_GEN_0, PWM_GEN_1, PWM_GEN_2, or PWM_GEN_3. ui32Trig specifies the interrupts and triggers to be disabled. | Disable interrupts for the specified PWM generator block. The specified interrupts and triggers for the PWM generator block are disabled. The ui32Trig parameter is the logical OR of PWM_INT_CNT_ZERO, PWM_INT_CNT_LOAD, PWM_INT_TRN_CNT_AD, PWM_INT_CNT_AU, PWM_INT_CNT_BD, PWM_TR_CNT_0, PWM_TR_CNT_AU, PWM_TR_CNT_AD, PWM_TR_CNT_BU, or PWM_TR_CNT_BD. |
| void PWMIntEnable( uint32_t ui32Base, uint32_t ui32GenFaults ) | ui32Base is the base address of the PWM module. ui32GenFaults contains the interrupts to be enabled. This parameter must be a logical OR of any of PWM_INT_GEN_0, PWM_INT_GEN_1, PWM_INT_GEN_2, PWM_INT_GEN_3, PWM_INT_FAULT0, PWM_INT_FAULT1, PWM_INT_FAULT2, PWM_INT_FAULT3. | Enable generator and fault interrupts for a PWM module. This function unmasks the specified interrupt by setting the specified bits of the interrupt enable register for the selected PWM module. |
| void PWMIntDisable( uint32_t ui32Base, uint32_t ui32GenFaults ) | ui32Base is the base address of the PWM module. ui32GenFaults contains the interrupts to be disabled. This parameter must be a logical OR of any of PWM_INT_GEN_0, PWM_INT_GEN_1, PWM_INT_GEN_2, PWM_INT_GEN_3, PWM_INT_FAULT0, PWM_INT_FAULT1, PWM_INT_FAULT2, PWM_INT_FAULT3. | Disable generator and fault interrupts for a PWM module. This function masks the specified interrupt by clearing the specified bits of the interrupt enable register for the selected PWM module. |
