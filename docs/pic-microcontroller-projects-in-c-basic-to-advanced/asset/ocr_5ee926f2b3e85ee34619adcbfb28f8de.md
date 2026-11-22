In this project, we shall be looking at how the standard 128 × 64 GLCD can be interfaced and used in microcontroller-based projects. In this simple project, we shall see how to display various shapes on the GLCD.

# The 128 × 64 Pixel GLCD

These GLCDs have dimensions of 7.8 × 7.0 cm and a thickness of 1.0 cm. The viewing area is 6.2 × 4.4 cm. The display consists of 128 × 64 pixels, organized as 128 pixels in the horizontal direction and 64 pixels in the vertical direction. The display operates with a +5-V supply, consumes typically 8-mA current, and comes with a built-in KS0108-type display controller. A backlight LED is provided for visibility in low ambient light conditions. This LED consumes about 360 mA when operated. Basically two controllers are used internally: one for segments 1–64, and the other one for segments 65–128.

The display is connected to the external world through a 20-pin SIL (Single-In-Line) type connector. Table 7.16 gives the pin numbers and corresponding pin names.

The description of each pin is as follows:

/CSA, /CSB: Chip select pins for the two controllers. The display is logically divided into two sections, and these signals control which half should be enabled at any time.

# Table 7.16: 128 × 64 Pixel GLCD Pin Configuration.

| Pin No | Pin Name | Function |
| :--- | :--- | :--- |
| 1 | \CSA or CS1 | Chip select for controller 1 |
| 2 | \CSB or CS2 | Chip select for controller 2 |
| 3 | Vss | Ground |
| 4 | Vdd | + 5 V |
| 5 | V0 | Contrast adjustment |
| 6 | D/I | Register select |
| 7 | R/W | Read-write |
| 8 | E | Enable |
| 9 | DB0 | Data bus bit 0 |
| 10 | DB1 | Data bus bit 1 |
| 11 | DB2 | Data bus bit 2 |
| 12 | DB3 | Data bus bit 3 |
| 13 | DB4 | Data bus bit 4 |
| 14 | DB5 | Data bus bit 5 |
| 15 | DB6 | Data bus bit 6 |
| 16 | DB7 | Data bus bit 7 |
| 17 | RST | Reset |
| 18 | VEE | Negative voltage |
| 19 | A | LED +4.2 V |
| 20 | K | LED ground |