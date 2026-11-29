```
```
.text:0040134E ; ----------------------------------------------
.text:0040134E
.text:0040134E loc_40134E:                          ; CODE XREF: sub_4012E4+4D↑j
```
```

For navigational purposes, IDA treats two additional display entities as navigational targets. First, cross-references (shown at ❷ here) are treated as navigational targets. Cross-references are generally formatted as a name and a hex offset. The cross-reference at the right of loc_40134E in the previous listing refers to a location that is 4D₁₆ or 77₁₀ bytes beyond the start of sub_4012E4. Double-clicking the cross-reference text will jump the display to the referencing location (00401331 in this case). Cross-references are covered in more detail in Chapter 9.

The second type of display entity afforded special treatment in a navigational sense is one that uses hexadecimal values. If a displayed hexadecimal value represents a valid virtual address within the binary, then double-clicking the value will reposition the disassembly window to display the selected virtual address. In the listing that follows, double-clicking any of the values indicated by ❶ will jump the display, because each is a valid virtual address within the given binary, while double-clicking any of the values indicated by ❸ will have no effect.

```
```
.data:00409013    db    ❶4
.data:00409014    dd    ❶403780h
.data:00409018    db    ❶0
.data:00409019    db    ❶0Ah
.data:0040901A    dd    ❶404590h
.data:0040901E    db    ❶0
.data:0040901F    db    ❶0Ah
.data:00409020    dd    ❶404DA8h
```
```

A final note about double-click navigation concerns the IDA Output window, which is most often used to display informational messages. When a navigational target, as previously described, appears as the first item in a message, double clicking the message will jump the display to the indicated target.

```
```
Propagating type information...
Function argument information has been propagated
The initial autoanalysis has been finished.
❷ 40134e is an interesting location
❷ Testing: 40134e
❸ loc_4013B7
❸ Testing: loc_4013B7
```
```

In the Output window excerpt just shown, the two messages indicated by ❷ can be used to navigate to the addresses indicated at the start of the respective messages. Double-clicking any of the other messages, including those at ❸, will result in no action at all.