# Table 6.4: Coefficients for Temperature Correction

| VDD | d₁ (°C) | d₁ (°F) |
|---|---|---|
| 5 | −40.1 | −40.2 |
| 4 | −39.8 | −39.6 |
| 3.5 | −39.7 | −39.5 |
| 3 | −39.6 | −39.3 |
| 2.5 | −39.4 | −38.9 |

| SO_T | D₂ (°C) | D₂ (°F) |
|---|---|---|
| 14 bits | 0.01 | 0.018 |
| 12 bits | 0.04 | 0.072 |

![](bbox=[0.28, 0.335, 0.7, 0.535])

Figure 6.68: Block Diagram of the Project.

The project was tested using a plug-in SHT11 module (manufactured by mikroElektronika) together with the EasyPIC V7 development board, where the module was connected to the PORTC I/O connector located at the edge of the EasyPIC V7 development board (Figure 6.70).

# Project PDL

The PDL of this project is given in Figure 6.71.

# Project Program

mikroC Pro for PIC

The program listing of the project is shown in Figure 6.72 (MIKROC-SHT11.C). At the beginning of the program, the connections between the LCD and the microcontroller are defined. Then, the connections between the SHT11 sensor and the microcontroller are