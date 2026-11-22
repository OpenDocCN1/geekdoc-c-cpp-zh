```
```c
else
{
    RED_LED = 0;
    GREEN_LED = 1;        // Probe at logic 1
}
else
{
    T1STOUT = 0;          // Set RC4 = 0
    _delay_ms(1);         // Small delay
    #if(TSTIN == 0)
    {
        // Check RC3. If RC3 = 0
        GREEN_LED = 0;
        RED_LED = 1;      // Probe at logic 0
    }
}
}
```
```

# Figure 5.20 cont'd

![](bbox=[0.25, 0.42, 0.75, 0.54])

# Figure 5.21: Block Diagram of the Project.

mode using 290-Ω current limiting resistors. A push-button switch is connected to bit 0 of PORTB (RB0) using a pull-up resistor. The microcontroller is operated from an 8-MHz crystal connected between pins OSC1 and OSC2.

If you are using the EasyPIC V7 development board, then make sure that the following jumpers are configured. Push-button switch RB0 on the board can be pressed to generate a dice number.

+   - DIP switch SW3: PORTC ON
+   - Jumper J17 (Button Press Level): GND

![](bbox=[0.25, 0.81, 0.75, 0.89])

# Figure 5.22: LED Dice.