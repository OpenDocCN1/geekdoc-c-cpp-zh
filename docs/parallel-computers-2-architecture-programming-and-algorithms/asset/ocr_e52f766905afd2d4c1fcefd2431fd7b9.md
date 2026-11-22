An instruction which references memory contains two 7-bit address fields. One specifies a row or column number and the other a 7-bit offset in memory. These addresses are added to the contents of the modifier register (figure 3.31(b)) to form the absolute address. A carry across into the memory address is only allowed in instructions which reference rows. For instructions which reference columns the column number is truncated to 6 bits to give a value modulo 64.

In instructions which shift data through the PE array, the two address fields specify a relative address across the array. One field is used to specify the geometry and direction of the shift, and the other is used as a shift count. Both may be modified with the contents of an mcu register having the format given in figure 3.31(c). The possible values of direction are self, N, S, E and W. Geometry has four possibilities, giving row and column geometries which may be set independently to plane or cyclic.

With either form of addressing, no modification is performed if the modifier field is set to zero. Thus register zero cannot be used as a modifier. We will not attempt to describe all instruction types here, the interested reader should consult the DAP APAL assembly language manual (ICL 1979c).

# TABLE 3.4 Summary of DAP instructions.

| Register - register | Register - memory |
|---|---|
| 1-bit addition | 1-bit addition to store |
| Full or half add, sum to Q, carry to C | Full or half add, sum to store, carry to C |
| Vector addition | |
| Ripplly carry add Q - Q + C | |
| Transmit Register-to-register within PE, includes shift instructions | Load/store Load and store Q and A registers (rows, columns or entire store plane) |
| MCU/array Load MCU registers, broadcast or write selectively to/from Q and A | mcu/store Load MCU registers, broadcast or write selectively to/from store |
| MCU only Control, logic and arithmetic on MCU registers | |