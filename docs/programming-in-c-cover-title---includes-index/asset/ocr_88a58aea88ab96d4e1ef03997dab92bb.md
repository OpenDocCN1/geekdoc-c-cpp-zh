| S.No | int No. | Purpose | Service | Inputs | Returns | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| | | | | card characters are not allowed. ES:DI: segment: offset address of new name of file. Wild card characters are not allowed. | Carry flag-set AX=error code | |
| 11. | 0x33 | Mouse | | | | |
| i. | | Reset mouse and get status | 0 | AX=0x00 | AX=0xFFFF is mouse support is available AX=0 if mouse support is not available BX-number of buttons | Resets mouse to default driver values. Mouse is positioned to screen centre. Mouse cursor is reset and hidden |
| ii. | | Show mouse cursor | 1 | AX=0x01 | Nothing | |
| iii. | | Hide mouse pointer | 2 | AX=0x02 | Nothing | |
| iv. | | Get mouse position and button status | 3 | AX=0x03 | CX-horizontal x position (0-639) DX-vertical y position (0-199) BX-Button status | The bits of BX signifies: Bit(s) Description 0 Left button pressed 1 Right button pressed 2 Center button pressed |
| v. | | Set mouse cursor position | 4 | AX=0x04 CX-horizontal position DX-vertical position | Nothing | Default cursor position is at the screen center. The position must be within the range of the current video mode. The position may be rounded to fit screen mode resolution |
| vi. | | Set mouse horizontal Min/Max position | 7 | AX=0x07 CX-maximum horizontal position DX-maximum horizontal position | Nothing | Restricts mouse horizontal movement to window. If minimum value is greater than the maximum value, the values are swapped |
| vii. | | Set mouse vertical Min/Max position | 8 | AX=0x08 CX-maximum vertical position DX-maximum vertical position | Nothing | Restricts mouse vertical movement to window. If minimum value is greater than the maximum value, the values are swapped |