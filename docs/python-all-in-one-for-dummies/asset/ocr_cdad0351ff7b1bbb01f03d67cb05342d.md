# ANALOG VERSUS DIGITAL: THE DEBATE CONTINUES

The differences between analog and digital signals are both simple and confusing. A digital signal has a value of 1 or 0. That's it. Analog voltages can have any voltage value, such as 1.2V, 3.14198V, or any other floating-point value. So with analog, you can have many different voltages. Now for the more complicated part. We represent a 1 on the devices we're talking about here as a 5V signal, and a 0 as a 0V signal. And it's even more complicated than that. Typically, any signal above about 2.5V can be considered a 1, and anything less than 0.7V can be considered a 0 if read by a digital port. For this book, we just treat signals as digital or analog and leave it at that.

An analog signal is used when it's important to know what voltage is present at the signal input or output. For example, suppose that a value of 1.420V coming from a moisture sensor indicates a dry plant, and a voltage of 3.342V indicates that the plant has plenty of water. Because the values between 1.420V and 3.342V indicate how dry the plant is, it's important to know the actual voltage number. Later, we discuss how to read an analog voltage into a digital computer by converting the analog voltage into a digital number by the use of an analog-to-digital converter (ADC). Then our computer can tell whether the plant is dry or not!

The sensor shown in Figure 2-9 is a SI1145 sunlight I2C sensor. It measures not only the visible sunlight strength but also the infrared (IR) and ultraviolet (UV) compounds. This inexpensive sensor can tell you whether you're going to get sunburned as well as if your plants are happy! (The sensor is the little colored chip marked U1; it has a clear top to let light through.)

![](bbox=[0.253, 0.63, 0.633, 0.893])

FIGURE 2-9 The Grove I2C sunlight sensor.