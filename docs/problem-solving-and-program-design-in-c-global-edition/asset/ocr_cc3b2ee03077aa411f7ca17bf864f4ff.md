should guess a depth a little higher; if the flow is too high, the user should guess a depth a little lower. The guessing is repeated until the computed flow is within 0.1% of the flow desired.

To help the user make an initial guess, the program should display the flow for half channel depth. Note the example run:

```
At a depth of 5.0000 feet, the flow is 641.3255 cubic feet per second.

Enter your initial guess for the channel depth
when the flow is 1000.0000 cubic feet per second
Enter guess> 6.0

Depth: 6.0000 Flow: 825.5906 cfs Target: 1000.0000 cfs
Difference: 174.4094 Error: 17.4409 percent
Enter guess> 7.0

Depth: 7.0000 Flow: 1017.7784 cfs Target: 1000.0000 cfs
Difference: -17.7784 Error: -1.7778 percent

Enter guess> 6.8
```

12. The table below lists approximations in meters of the longest wavelengths in each region of the electromagnetic spectrum. The final column gives these lengths as they would be represented in C scientific notation. You can see that the "E" would be read as "times 10 to the power." Numbers in this format can be used as constants. They can be scanned in using the %lf placeholder. However, to output a number in scientific notation, use the %e placeholder. Note that visible light makes up a tiny fraction of the full spectrum. Write a program that repeatedly prompts the user to enter a wavelength in scientific notation (or zero to quit) and displays for each entry the wavelength and the region of the spectrum into which it falls. Note that zero is used as a sentinel, so no region should be displayed when the user enters zero.

# Regions of the Electromagnetic Spectrum

| | Longest Wavelength | C Scientific Notation |
|---|---|---|
| gamma ray | 3 x 10^-11 m | 3E-11 |
| X-ray | 3 x 10^-9 m | 3E-9 |
| ultraviolet | 4 x 10^-7 m | 4E-7 |
| visible | 7 x 10^-7 m | 7E-7 |
| infrared | 1.4 x 10^-3 m | 1.4E-5 |
| microwave | 0.1 m | 1.0E-1 |
| radio wave | longer | |