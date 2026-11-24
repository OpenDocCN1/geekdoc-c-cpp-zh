>> Digital I2C: A general interface used for communicating with sensors. I2C is pronounced "I squared C" for inter-integrated circuit bus.

>> Digital SPI: An interface using 1s and 0s and timing to produce a serial peripheral interface.

In this book, we deal with sensors using digital inputs, analog inputs, and digital I2C interfaces. SPI is a similar interface to I2C that is supported by many sensors. Why not use SPI in this book? I2C is just simpler. Most SPI parts also have an I2C interface on the chip.

To understand the I2C interface, it helps to know what an I2C bus is. An I2C bus is often used to communicate with chips or sensors that are on the same board or located physically close to the CPU. I2C was developed by Phillips (now NXP Semiconductors). To get around hardware licensing issues (which have largely gone away), the bus is often called TWI (two-wire interface), SMBus, developed by Intel, is a subset of I2C that defines the protocols more strictly. Both the Arduino and the Raspberry Pi support the I2C bus.

Every sensor on the I2C bus has an address. For example, the address of the HDC1080 temperature and humidity sensor we use in this chapter has an address of 0x0. The 0x means that the number that follows is in hexadecimal notation — base 16 instead of base 10 (our normal numbering system).

I2C provides good support for slow, close peripheral devices that need to be addressed only occasionally. For example, a temperature-measuring device generally changes very slowly, so it’s a good candidate for an I2C interface, whereas a camera, which generates lots of data quickly and potentially changes often, is not.

I2C uses only two bidirectional open-drain lines: a serial clock line (SCL) and a serial data line (SDA), which is similar to two serial data lines next to each other Open-drain means the device can pull a level down to ground (0) but can’t pull the line up to Vdd (1). Thus, a requirement of the I2C bus is that both lines are pulled up to Vdd using a resistor. Not properly pulling up the lines is the first and most common mistake people make when they first use an I2C bus. The Pi2Grover board we use in this book contains 10K Ohm pullup resistors, so you don’t have to worry about connecting pullups to the SDA and SCL signals.

You can connect two types of devices to an I2C bus: controlling devices and worker devices. Typically, you have one controlling device (the Raspberry Pi, in our case) and multiple worker sensors, each with an individual 7-bit address, as shown in Figure 3-1.