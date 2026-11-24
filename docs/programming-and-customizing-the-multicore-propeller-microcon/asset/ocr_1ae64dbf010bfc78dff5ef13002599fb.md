![](bbox=[0.16, 0.11, 0.66, 0.36])

Figure 4-6 P16 input state display.

Keep in mind that the pushbutton is just one example of an on/off sensor. Also keep in mind that once the code has acquired that 1 or 0 measurement, it’s up to the application designer to decide what to do with the information and write code to make it so. The Spin language has lots of flexibility. Pushbutton Decisions.spin shows a simple next step that calls different methods, depending on whether the sensor is sending the on/off signal. In Fig. 4-5, the pushbutton is the circuit sending those signals, but again, some completely different sensor could be sending on/off signals. While the program’s Pressed and NotPressed methods just display some simple messages, an application might instead acquire a timestamp, move an actuator, update a display, start a mechatronic calibration sequence, sound an alarm, make a phone call, or maybe all of the above. With the Propeller microcontroller, all the tasks might even be performed in parallel by separate cogs.

```
" Pushbutton Decisions.spin

CON

_clkmode = xtal1 + pll16x       ' Crystal and PLL settings.
_xinfreq = 5_000_000           ' 5 MHz crystal x 16 = 80 MHz

OBJ

pst : "Parallax Serial Terminal" ' Serial communication object

PUB Go

pst.Start(115200)              ' Start Parallax Serial Terminal
```