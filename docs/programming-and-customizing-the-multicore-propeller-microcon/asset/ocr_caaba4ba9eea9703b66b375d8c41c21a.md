![](bbox=[0.13, 0.1, 0.88, 0.26])

The left side of Fig. 3-12 shows the Propeller Demo Board's 3-bit D/A converter (DAC) circuit that the application uses to generate baseband video with the TV_Terminal object. This circuit is also built into the Propeller Professional Development Board, and it can be constructed on the Propeller Education Kit breadboard and the Propeller Proto Board using the Parallax RCA-to–Breadboard adapter. The right side of Fig. 3-12 shows the PS/2 Keyboard circuit from the Propeller Demo Board. This circuit is also built into the Propeller Professional Development Board and can be constructed on the Propeller Education Kit breadboard with the Parallax PS/2 to Breadboard Adapter, or on the Propeller Proto Board with either the PS/2 to Breadboard Adapter or the Propeller Proto Board Accessory Kit. The Keyboard_Demo.spin object's OBJ block declares the TV_Terminal and keyboard objects, giving them the nicknames term and kb. Both of these objects have Start methods, so both the TV terminal and keyboard processes get launched into other cogs. The application's repeat loop then takes the result of the keyboard object's getkey method and passes it to the TV_Terminal object's hex method, which displays the hexadecimal value of the keyboard key that was pressed on the TV.

```
' Keyboard_Demo.spin

CON
    _clkmode    = xtal1 + pll16x
    _xinfreq    = 5_000_000

OBJ
    term  : "tv_terminal"
    kb    : "keyboard"

PUB start | i

    'start the tv terminal
    term.start(12)
    term.str(string("Keyboard Demo...",13))
```