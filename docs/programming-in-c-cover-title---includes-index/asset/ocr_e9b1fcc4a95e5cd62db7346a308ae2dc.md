| | | | | | |
|---|---|---|---|---|---|
| | | | | CH-century in BCD | |
| vi. | | Set date in CMOS time/date chip | 5 | AH=0x05 DL=day in BCD DH=month in BCD CL=year in BCD CH=century in BCD | Nothing |
| vii. | | Set alarm in CMOS time/date chip | 6 | AH=0x06 CH=hours in BCD CL=minutes in BCD DH=seconds in BCD | If successful: Clear flag is clear If unsuccessful: Carry flag is set |
| viii. | | Reset alarm | 7 | AH=0x07 | Nothing |
| 10. | 0x21 | DOS services | | | |
| i. | | Terminate program | 0 | AH=0x00 CS=PSP segment address | Nothing |
| ii. | | Read character from standard input, with echo | 1 | AH=0x01 | AL-character read | Waits for keyboard input from STDIN and echoes to STDOUT |
| iii. | | Write character to standard output | 2 | AH=0x02 DL=character to write | AL-last character output | Outputs character to STDOUT |
| iv. | | Read character from STDAUX | 3 | AH=0x03 | AL-character read | Wait for character and reads from STDAUX |
| v. | | Write character to STDAUX | 4 | AH=0x04 DL=character to write | Nothing | Sends character in DL to STDAUX. It waits until STDAUX is available |
| vi. | | Write character to printer | 5 | AH=0x05 DL=character to print | Nothing | Sends character in DL to STD-PRN i.e. standard print stream. It waits until STDPRN device is ready before output |
| vii. | | Direct console I/O | 6 | AH=0x06 DL=(0-FE) character to output. =FF if console input request | AL=input character if console input request | Reads from or writes to the console device depending upon the value of DL |