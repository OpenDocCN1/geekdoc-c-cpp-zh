![](bbox=[0.263, 0.079, 0.622, 0.35])

FIGURE 2-12: Grove Male Header cables.

> To use a patch cable, you have to figure out what pin goes where, and that determination is based on the type of sensor and the interface. Grove connectors support four kinds of interfaces, as we talk about earlier in this chapter. Be careful and make sure you check twice before applying power!

# The Adafruit Ultimate GPS

An example of a Grove patch cable connection uses a GPS module that uses a serial interface. The Adafruit Ultimate GPS connects to a Raspberry Pi or an Arduino through a serial interface (UART). To use Grove connectors, we connect the cable in the following way:

+   Pin 1 – Yellow (TX)
+   Pin 2 – White (RX)
+   Pin 3 – Red (VIN)
+   Pin 4 – Black (GND)

> Note that serial connectors are a bit odd in that you need to connect RX on the Grove connector to TX on the sensor, and TX on the Grove connector to RX on the sensor. (See Figure 2-13.) Flipping these lines is the most common mistake in hooking up a serial interface.