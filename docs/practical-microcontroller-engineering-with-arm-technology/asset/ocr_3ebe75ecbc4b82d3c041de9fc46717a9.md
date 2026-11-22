volatile means that the data written into this address can be modified, which is opposite to the keyword const. The whole address is defined as “((volatile uint32_t *) 0x400040000)”, and the first * points to the starting bit on this address (totally 32-bit on this register). Only the lowest 8 bits in GPIO_PORTA are used even if it has 32bits. The first is pointed to the entire 8 bits of GPIO_PORTA, exactly pointing to the starting bit. This register can be considered as a 2D array, such as DATA_R = {bit31}, {bit30}, ..., {bit1}, {bit0}}; since each single bit (pin) of this port may be accessed during the programming stage.

+   3. Similarly, you need to use the #define statement to define all port registers, interrupt numbers, and bit fields used for GPIO-related components. Two examples of these kind of definitions are

```
#define GPIO_PORTA_DATA_BITS_R ((volatile uint32_t *) 0x40004000)
#define INT_GPIOA 16
```

The first code line is to define specific bits on the PORTA; therefore only one * is used. The second line is to define the interrupt number for the PORTA.

Later on during your program development process, you can directly use these symbolic definitions to access all registers on related ports. You can use these registers to do inputs, outputs, and other functions by using logic AND or logic OR operations.

# 4.5.7 The TivaWare™ Peripheral Driver Library

The Tiva™ for C Series LaunchPad software, TivaWare™ for C Series, provides a set of complete software development tools and libraries to support the users to build their applications.

# 4.5.7.1 The Programming Models

In TivaWare™ for C Series software driver library, two programming models are provided to support the user’s program development: the Direct Register Access (DRA) model and the Software Driver (SD) model. Each model can be used independently or combined, based on the users’ needs for their applications or the programming environment desired by the developer.

The advantage of using the DRA model is that the target program can be developed in smaller size with higher efficiency. But the developers need to get very detailed knowledge about the processor and peripheral hardware architectures and interfacing configurations as well as detailed interfacing parameters. By using the SD model, the users do not need to know too much about the peripheral hardware architecture and interfacing configurations and can easily build their interfacing functions with the help of the driver library to control and interface to peripherals to get the desired objectives.

In the SD model, a related Application Program Interface (API) is provided by the peripheral driver library and the API enables users to access and control the peripherals via a set of interfacing functions involved in that API. Because these drivers provide complete control of the peripherals in their normal mode of operation, it is possible to write an entire application without direct access to the hardware. This method provides for rapid development of the application without requiring detailed knowledge of how to