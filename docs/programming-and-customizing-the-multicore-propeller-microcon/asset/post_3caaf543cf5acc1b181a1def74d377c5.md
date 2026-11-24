
| PROPELLER PIN | PERIPHERAL | SIGNAL NAME DESCRIPTION |
| :--- | :--- | :--- |
| P1 | GPS TX | Receive pin from the GPS transmit |
| P2 | SD nCS | SD card chip select (low asserted) |
| P3 | SD DI | SD card data in |
| P4 | SD SCK | SD card clock in |
| P5 | SD DO | SD card data out |
| P6 | Barometer SCK | Barometer serial clock in |
| P7 | Barometer DO | Barometer data out |
| P8 | Barometer DI | Barometer data in |
| P9 | Barometer Master Clock | Barometer master clock input (32.768 kHz) |
| P12 | NTSC Out 0 | NTSC Output 0 |
| P13 | NTSC Out 1 | NTSC Output 1 |
| P14 | NTSC Out 2 | NTSC Output 2 |
| P15 | NTSC Out 3 | NTSC Output 3 |
| P16 | Start Switch | Start push button switch input |
| P17 | Stop Switch | Stop push button switch input |
| P18 | LED Mounted | LED indicator for SD card mounted. |
| P19 | LED GPS Sats | LED indicator enabled when satellite lock is 3 or greater |
| P20 | LED Heartbeat | LED indicator toggles when recording a data segment |
| P21 | LED Pressure Good | LED indicator for barometer temperature is in valid range |
| P22 | LED Recording | LED indicator enabled when logging is on |

To make this experiment easier to produce, we will use the Parallax Propeller Demo Board since it already has a number of hardware connections for TV video out, prototyping areas, and light-emitting diodes (LEDs) on board. Plus, it already has all the necessary components for operation, such as power supplies, EEPROM for program storage, clock inputs, and hardware-interfacing mechanical connections. For a GPS receiver, we will be using a Parallax GPS receiver module (Item Code: 28146). There is also a barometric pressure sensor module MS5540C by Intersema that we will cover in depth later on. Finally, a standard Secure Digital card is attached for data logging purposes.

As you can see from Table 9-1, we have only one data connection to the GPS. This is because on startup, the GPS is wired to output raw data at a constant rate that the Propeller will read in serially.

Next the Propeller is connected to an SD card using an SPI interface, meaning there is a Serial Clock, Data Out, and Data In connection from the Propeller to the SD card. The barometric pressure sensor uses a slightly modified SPI interface, but it also contains all of the same communication pins as does the SD card. One additional input into the barometric pressure sensor is the Master Clock pin input. Since the barometric pressure sensor contains its own built-in microcontroller for sampling the pressure sensor and communicating with outside devices (i.e., the Propeller), it requires an input clock for the CPU operation. The required clock rate is 32.768 kHz, and we will synthesize that frequency using the Propeller’s counter registers and output it from a pin on the Propeller into the input pin on the pressure sensor. This saves us from having to purchase an oscillator chip.

## WHY DO WE USE 32.768 kHz?

The 32.768 kHz signal is a common clock frequency that you may see often, especially in designs that call for a real-time clock (RTC). The reason why is that with a real-time clock, we are interested in keeping track of the time of day, and one of the easiest methods is to have an input crystal that oscillates at 32,768 cycles per second. This is not a random number, but rather it is 2^15. If we were to take this clock rate and input it into a 16-bit counter with outputs labeled Out[15:0], bit 15 would transition from a 0 to a 1 exactly one second after being reset. The 15th bit, or the most significant bit (MSB), could then be fed back into the reset of the counter so that the counter is self-resetting. Also the 15th bit could be fed into a much larger counter that keeps track of the number of seconds that have transpired since startup or last reset. Even though the pressure sensor does not have any RTC circuitry, at least not that we can read, the developers of the sensor probably choose this as its operating speed since many circuit boards do have this clock source available, and possibly to make calculations easier.

The Propeller is connected through a binary weighted resistor network to produce NTSC television output for data monitoring and status information. However, when road testing the sensors, a television is not immediately available so we will make use of an array of LEDs that can signal any potential problems and toggle an LED on and off for each sample recorded to the SD card. Take a look at the completed circuitry in Fig. 9-4.

## GPS RECEIVER

GPS stands for Global Positioning System. It was created as part of a United States Department of Defense (DOD) grant and is currently being supervised by the United States Air Force in Colorado. Initially developed in the early 1960s for the military, it became available for civilians in 1995.

A GPS receiver operates by receiving signals from a constellation of satellites that are orbiting the Earth (see Fig. 9-5). Thirty-two satellites orbit the Earth, allowing for

![](img/f49ac5502ff0e4268887508723e34748_343_0.png)

![](img/f49ac5502ff0e4268887508723e34748_343_1.png)

complete coverage with a little bit of overlap. Each satellite continuously transmits three messages at 50 bps for 30 s, yielding a message length of 1500 bits. Encoded in the first message is the time of week, the current week of the year, and the satellite health information. In the second message, the satellite broadcasts its current position, also known as its *ephemeris*. Finally, in the third message is a table of all the other satellites and the course positional information. The table of satellites is known as an *almanac*.

Each data transmission is modulated into a higher-frequency signal before being sent to earth. The two most common signals, L1 and L2, operate at 1575.42 MHz and 1227.60 MHz, respectively. The L1 signal carries the navigation message, a course-acquisition (C/A) code, and an encrypted precision (P) code. L2 contains another P code transmission. Civilian GPS receivers can only decode the course-acquisition code, and without further augmentation can only achieve a positional accuracy of around 3 m under low-atmospheric error conditions. The P code can achieve ten times better accuracy, or 30 cm, without additional help. Since the military controls the GPS satellites, they could potentially disable the C/A code in times of war or other extenuating circumstances, leaving only P code receivers that contain the correct decryption keys capable of operating.

A civilian GPS receiver geolocates itself by receiving the L1 signal through its antenna and then it demodulates and decodes the data stream. Upon receiving a message, it records the current time and compares it to the original time that the signal was sent encoded in the message. If T(s) is the time the message was sent and T(r) is the time the message was received, we can use the following to calculate the distance the GPS receiver is from the satellite:

Distance = |T(r) - T(s)| · c, where c = speed of light

We can think of the position of the GPS receiver as a point on a sphere, with the center of the sphere being the position of the satellite and the radius of the sphere equaling the distance calculated from the previous equation. If the GPS receiver is currently receiving transmission from three satellites, it may then use geometric trilateration to determine its current position as the intersection of the three spheres (see Fig. 9-6 for an illustration). A large problem arises if there are even slight differences between the receiver’s and the satellite’s clocks. For example, if there was a mismatch of 100 ns and we use the speed of light as the propagation speed of the radio signal through the ionosphere, this would lead to an error of

100 ns · c = 100 · 10^-9 · 299,792,458 m/s = 299.79 m of error!

Thus, the GPS receiver either needs to have a really expensive and accurate clock onboard or it can use positional information from more than three satellites to correct its clock and accurately produce a position. In practice, four satellites are required for a 3-D position fix unless other information, like current elevation, is known a priori.

GPS receivers are manufactured by many different vendors. This means that the information communicated by them can come in a form of a proprietary protocol. Fortunately
