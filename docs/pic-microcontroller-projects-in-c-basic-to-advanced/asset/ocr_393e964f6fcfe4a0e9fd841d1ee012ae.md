![](bbox=[0.28, 0.08, 0.72, 0.55])

# Figure 5.61: Circuit Diagram of the Project.

```
BEGIN
    Define LED connections with symbols
    Configure PORTD as digital outputs
    Configure RA0 as analog input
    Configure the A/D converter
    DO FOREVER
        Read analog data (voltage) from channel 0
        Convert the data into millivolts
        Display the data on one of the LEDs
        Wait 10 ms
    ENDO
END
```

# Figure 5.62: PDL of the Project.