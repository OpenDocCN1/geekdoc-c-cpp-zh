![](bbox=[0.156, 0.095, 0.895, 0.475])

Figure 8.56. The functional block diagram of BQ32000 RTC.

All of these registers can be accessed in terms of their unique addresses.

Each register, either normal or special, is an 8-bit register. Specially for the normal registers containing the time information, such as seconds, minutes and hours, each of them has seven bits (D6~D0) used to store the valid time information, but the MSB (D7) is used to store a function bit that can be used to perform some function to the RTC.

For three time information registers, SECONDS, MINUTES, and CENT_HOURS, the current time information is formatted in the BCD (0~9) coding. An example structure of this kind of register, SECONDS, is shown in Figure 8.57.

The STOP bit D7 is used to force the oscillator to stop oscillating. STOP is set to 0 (normal) on the initial application of power; on all subsequent power cycles, STOP remains unchanged. On the initial power application, STOP can be written to 1 (stop) and then written to 0 to force start the oscillator again.

The 10_SECOND bits (D6~D4) are the BCD representation of the number of tens of seconds on the clock, and the valid values are 0 to 5. The 1_SECOND bits (D3~D0) are also the BCD representation of the number of seconds on the clock with the valid values of 0 to 9.

| D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0 | BIT(S) |
|---|---|---|---|---|---|---|---|---|
| STOP | \multicolumn{4}{c|}{10_SECOND} | \multicolumn{4}{c|}{1_SECOND} | Name |
| r/w | \multicolumn{4}{c|}{r/w} | \multicolumn{4}{c|}{r/w} | Read/Write |
| 0 | X | X | X | X | X | X | X | X | Initial |
| UC | UC | UC | UC | UC | UC | UC | UC | UC | Cycle |

Figure 8.57. The bit field and function of the SECONDS register.