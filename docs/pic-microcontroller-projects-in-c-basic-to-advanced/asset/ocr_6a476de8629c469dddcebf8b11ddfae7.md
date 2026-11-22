The above operation requires floating point arithmetic. Instead, we can use long integer arithmetic to calculate the height with a good accuracy as follows:

h = 34 * T/1000

where T is a long integer.

Assuming that the PING))) device is mounted on a pole H centimeters high, the height of the person is simply given by

Height of person = H – h

The height is displayed on the LCD. After 1 s, the above process is repeated.

# Project Program

# mikroC Pro for PIC

The mikroC Pro for the PIC program is called MIKROC-HEIGHT.C and is shown in Figure 6.52. At the beginning of the main program, the LCD and ultrasonic module connections are defined, and PORTB and PORTD are configured as digital I/O ports. Then, the LCD is initialized, and the heading “HEIGHT” is displayed on the LCD for 2 s. Timer register T0CON is configured so that TIMER0 operates in a 16-bit counter mode with the count rate of 1 µs. Timer0 prescaler is set to 2.

The height calculation is carried out inside an endless loop formed using a for loop. Inside this loop, the counter is cleared, a pulse is sent to the ultrasonic module, counter is started, and the program waits until the echo signal is received. When the echo signal is received, the counter is stopped, and the total elapsed time is read and stored in variable Tm. Then, the height of the person is calculated and stored in variable Person_Height. This number is converted into a string in variable Txt and is displayed on the LCD. The program repeats after a 1 s delay. If, for example, the person’s height is 150 cm, it is displayed in the following format:

```
Height (cm)
150
```

The program given in Figure 6.52 can be improved by the following modifications:

+   • The height calculation can be done using floating point arithmetic to get more accurate results.

+   • The program assumes that the speed of sound in the air is fixed and is 340 m/s. In reality, the speed of sound in the air depends on several factors such as the ambient temperature and to a lesser extent the atmospheric pressure and relative humidity. A temperature sensor can be added to the project and more accurate results for the speed can be obtained.