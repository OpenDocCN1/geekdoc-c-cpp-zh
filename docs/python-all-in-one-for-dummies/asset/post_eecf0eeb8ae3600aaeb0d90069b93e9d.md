
![](img/7f07dcc8ee929b72c94844fa5e6c32d1_521_0.png)

FIGURE 2-13: A close-up of the Adafruit GPS with a Grove patch cable.

From this example, you can see how easy it is to interface non-Grove boards to the Raspberry Pi! With this simple patch and the Adafruit board noted previously, your Raspberry Pi can talk to the GPS system and actually find out where your computer is located! This is only one of many, many sensors and boards available to be connected to Grove patch cables.

Now that you understand how to hook up Grove modules, cables, and connectors, it's time to start building more complex projects in the next chapter.

## Chapter 3
### Sensing the World

Sensors for the Raspberry Pi and other small computers number in the thousands. From detecting people in front of your computer with a passive infrared (PIR) sensor to detecting a myriad of environmental conditions (temperature, humidity, air quality, and so on), your computer can monitor the physical world in many inexpensive ways. In this chapter, you discover how to program your computer to communicate with these sensors.

To download the code for this chapter, go to www.dummies.com/go/pythonaiofd3e, scroll down to the Downloads link, and click the link for the Book 6 code.

### Understanding I2C

For a computer to talk to sensors, it needs an interface. An interface consists of a hardware interface, which contains pins, types, and voltage levels, and a software interface, which is usually called a driver or an application programming interface (API). In this book, the software interface is a Python module.

You get data to your computer from your outside sensors in four major ways:

- Digital input: GPIO pins programmed to be input lines.
- Analog input: Analog values that go through an analog-to-digital converter (ADC) to be read by a computer.
- Digital I2C: A general interface used for communicating with sensors. I2C is pronounced "I squared C" for inter-integrated circuit bus.
- Digital SPI: An interface using 1s and 0s and timing to produce a serial peripheral interface.

In this book, we deal with sensors using digital inputs, analog inputs, and digital I2C interfaces. SPI is a similar interface to I2C that is supported by many sensors. Why not use SPI in this book? I2C is just simpler. Most SPI parts also have an I2C interface on the chip.

To understand the I2C interface, it helps to know what an I2C bus is. An I2C bus is often used to communicate with chips or sensors that are on the same board or located physically close to the CPU. I2C was developed by Philips (now NXP Semiconductors). To get around hardware licensing issues (which have largely gone away), the bus is often called TWI (two-wire interface). SMBus, developed by Intel, is a subset of I2C that defines the protocols more strictly. Both the Arduino and the Raspberry Pi support the I2C bus.

Every sensor on the I2C bus has an address. For example, the address of the HDC1080 temperature and humidity sensor we use in this chapter has an address of 0x40. The 0x means that the number that follows is in hexadecimal notation — base 16 instead of base 10 (our normal numbering system).

I2C provides good support for slow, close peripheral devices that need to be addressed only occasionally. For example, a temperature-measuring device generally changes very slowly, so it’s a good candidate for an I2C interface, whereas a camera, which generates lots of data quickly and potentially changes often, is not.

I2C uses only two bidirectional open-drain lines: a serial clock line (SCL) and a serial data line (SDA), which is similar to two serial data lines next to each other. Open-drain means the device can pull a level down to ground (0) but can’t pull the line up to Vdd (1). Thus, a requirement of the I2C bus is that both lines are pulled up to Vdd using a resistor. Not properly pulling up the lines is the first and most common mistake people make when they first use an I2C bus. The Pi2Grover board we use in this book contains 10K Ohm pullup resistors, so you don’t have to worry about connecting pullups to the SDA and SCL signals.

You can connect two types of devices to an I2C bus: controlling devices and worker devices. Typically, you have one controlling device (the Raspberry Pi, in our case) and multiple worker sensors, each with an individual 7-bit address, as shown in Figure 3-1.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_524_0.png)

A protocol defines how a bus behaves and is used. The I2C protocol uses three types of messages:

- Digital single message where a controller writes data to a worker
- Digital single message where a controller reads data from a worker
- Digital combined messages, where a controller issues at least two reads or writes or both to one or more workers

Luckily for us, almost all the complexity of dealing with the I2C bus is hidden by Python drivers and libraries.

## Enabling I2C on the Raspberry Pi

> **TIP** To use the I2C bus on the Raspberry Pi, you need to make sure that it's enabled in the operating system. Here is a good tutorial from Adafruit on how to do just that: https://learn.adafruit.com/adafruits-raspberry-pi-lesson-4-gpio-setup/configuring-i2c.

Did you enable I2C correctly? The easy way to check is to type the following command in the Terminal pane:

```
sudo i2cdetect -y 1
```

If it returns the following:

```
-bash: i2cdetect: command not found
```

you have not enabled your I2C bus. Repeat the tutorial to fix this.

On the other hand, if it returns this:

```
  0 1 2 3 4 5 6 7 8 9 a b c d e f
00: - - - - - - - - - - - - - - - -
10: - - - - - - - - - - - - - - - -
20: - - - - - - - - - - - - - - - -
30: - - - - - - - - - - - - - - - -
40: - - - - - - - - - - - - - - - -
50: - - - - - - - - - - - - - - - -
60: - - - - - - - - - - - - - - - -
70: - - - - - - - - - - - - - -
```

you have been successful! The dashes mean there are no sensors on the I2C bus.

### The hardware for reading temperature and humidity

To talk to an I2C device, you should have one on the bus. We start with the HDC1080 temperature and humidity sensor, which is shown in Figure 3-2. You can get one of these inexpensive sensors through Amazon.com (https://amzn.to/3SSo1v). Remember that you only need to connect Power (VCC or VDD), Ground (GND), the Clock (SCL), and Data (SDA) for the sensor to work. You might have to solder some pins. You can find lots of tutorials on how to solder on the web. It's much easier than you think.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_525_0.png)

FIGURE 3-2 HDC1080 temperature and humidity sensor.

### THE HDC1080 TEMPERATURE AND HUMIDITY SENSOR

The HDC1080 temperature and humidity sensor is an amazing device considering that it costs about $9. The HDC1080 is located at I2C address 0x40.

The Grove temperature and humidity sensor (HDC1080) utilizes the HDC1080 sensor chip from Texas Instruments and provides excellent measurement accuracy at very low power. The sensor measures humidity based on a novel capacitive sensor. The humidity and temperature sensors are factory calibrated. The innovative WLCSP (wafer-level chip-scale package) simplifies board design with the use of an ultra-compact package. The HDC1080 is functional within the full -40°C to +125°C temperature range, and 0–100 percent relative humidity range. The accuracy of the chip is +/- 3 percent for the relative humidity and +/- 0.2C for the temperature.

Note: If you buy a non-Grove sensor on Amazon, you’ll need a female-to-Grove patch cable, as discussed in Chapter 2 of this minibook.

In either case, you need the Pi2Grover Raspberry-Pi-to-Grove converter, which was described in Chapters 1 and 2 of this minibook and is also available at https://shop.switchdoc.com.

Now you can install the HDC1080 I2C sensor on your Raspberry Pi. Follow these steps:

1. Shut down your Raspberry Pi by typing sudo halt on the command line (or by choosing Shutdown from the GUI menu). Then, when the yellow LED has stopped blinking, unplug the power from your Raspberry Pi.

The sudo halt command prepares the SD card on the Raspberry Pi for shutdown. Just unplugging your Raspberry Pi may not always corrupt the card, but if it does, repairing the card is a long, technical, irritating process.

Always shut down the Raspberry Pi before plugging anything into it or pulling anything out of it. Exceptions are USB ports, audio cables, and Ethernet cables, which are designed to support hot plugging.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_526_0.png)

2. Plug a Grove cable into the HDC1080, as shown in Figure 3-3.

![](img/7f07dcc8ee929b72c94844fa5e6c32d1_526_1.png)

We are using the SwitchDoc Labs HDC1080. If you’re using a non-Grove Amazon device, you need to use a Grove patch cable, as described in Chapter 2 of this minibook.
