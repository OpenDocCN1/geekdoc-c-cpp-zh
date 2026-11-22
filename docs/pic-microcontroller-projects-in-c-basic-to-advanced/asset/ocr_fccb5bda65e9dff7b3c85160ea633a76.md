```
BEGIN
    Define the LCD connections
    Define PING() connection
    Define PORTD as digital
    Configure PORTB as digital
    Initialize LCD
    Send start-up message to the LCD
    Configure Timer0 as 16-bit counter with count time of 1 µs
DO FOREVER
    Send a pulse to the ultrasonic module
    Start timer
    Wait until echo pulse is received
    Calculate the elapsed time
    Divide the time by 2 to find the time to the object
    Calculate the distance to the object
    Calculate the height of the person (h-h)
    Display the height of the person on the LCD
    Wait 1 s
ENDDO
END
```

Figure 6.51: PDL of the Project.

object, and then bounces back and is received by the RX sensor. The PING))) provides an output pulse to the microcontroller that will terminate when the echo is detected, and thus, the width of this pulse is proportional to the distance to the target.

An LCD, connected to PORTB, is used to display the height of the person.

# Project PDL

The PDL of the project is shown in Figure 6.51. Timer0 of the microcontroller is configured to operate as a counter in the 16-bit mode, and the count time is set to 1 µs using a prescaler value of 2, where with a clock period of 0.125 µs, the count time is given by

Count time = 4 x 0.125 x Prescaler = 4 x 0.125 x 2 = 1 µs.

For a prescaler of 2, the lower 2 bits of register T0CON must be loaded with “00”.

Assuming that the total measured time is Tm, then the distance h to the object will be (assuming that the speed of sound in air is 340 m/s, or 34 cm/ms, or 0.034 cm/µs):

T = Tm/2           (time T to the object in microseconds)
h = 0.034 * T      (Distance = Speed x Time, where h is in cm)

where T is the time it takes for the signal to echo back after hitting the object. Tm is the total time in microseconds measured by Timer0. The distance h in the above equation is in centimeters, and the time T is in microseconds.