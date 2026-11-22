# Table 7.36. GPIO API functions used to configure and set up PWM modules.

| API Function | Parameters | Description |
| :--- | :--- | :--- |
| void GPIOPinTypePWM(uint32_t ui32Port, uint32_t ui32Pins) | ui32Port is the base address of the GPIO port. ui32Pins is the bit-packed representation of the pin(s). | The PWM pins must be properly configured for the PWM peripheral to function correctly. This function provides a typical configuration for those pin(s). The pin(s) are specified using a bit-packed byte, where each bit that is set identifies the pin to be accessed, and bit 0 of the byte represents GPIO port pin 0, bit 1 represents GPIO port pin 1, and so on. This function cannot be used to turn any pin into a PWM pin; it only configures a PWM pin for proper operation. Devices with flexible pin muxing may also require a GPIOPinConfigure() function call. |
| void GPIOPinConfigure(uint32_t ui32PinConfig) | ui32PinConfig is the pin configuration value, specified as only one of the following: GPIO_PA0_M0PWM0, GPIO_PB7_M0PWM1, ..., GPIO_PF0_M1PWM4, or GPIO_PF1_M1PWM5 values. | Configure the pin mux to selects the peripheral function associated with a particular GPIO pin. Only one peripheral function at a time can be associated with a GPIO pin, and each peripheral function should only be associated with a single GPIO pin at a time. The available mappings are supplied on a per-device basis in pin_map.h. |

be used as a PWM pin. These macros are defined in the system header file gpio.h, such as GPIO_PIN_0, GPIO_PIN_1, until GPIO_PIN_7, can be used for this argument.

# 7.7.2 PWM Output Control Functions

The API functions involved in this group include:

+   * PWMDeadBandEnable(): Enable the Dead-Band Block and its Function.
+   * PWMDeadBandDisable(): Disable the Dead-Band Block and its Function.
+   * PWMOutputInvert(): Invert the PWM Output Signal.
+   * PWMOutputState(): Enable or Disable the Selected PWM Outputs.
+   * PWMOutputUpdateMode(): Set the Update Mode or Synchronization Mode to the PWM Outputs.

Table 7.37 shows the API functions used to control the PWM outputs. These functions are used to control the PWM output properties, such as the inversion of the outputs, synchronization of the outputs, enabling or disabling the outputs, and enabling or disabling the dead-band block functions.

# 7.7.3 PWM Interrupt and Fault Control Functions

The API functions involved in this group include:

+   * PWMGenIntRegister(): Register an Interrupt Handler for the Selected PWM Generator.
+   * PWMGenIntClear(): Clear a PWM Generator Interrupt.
+   * PWMGenIntTrigEnable(): Enable Interrupts and Triggers for Selected PWM Generators.