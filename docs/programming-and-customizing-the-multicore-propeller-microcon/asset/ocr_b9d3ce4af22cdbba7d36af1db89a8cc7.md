+   _XINFREQ Application-defined external clock frequency (read-only)
+   _STACK Application-defined stack space to reserve (read-only)
+   _FREE Application-defined free space to reserve (read-only)
+   RCFAST Constant for _CLKMODE: internal fast oscillator
+   RCSLOW Constant for _CLKMODE: internal slow oscillator
+   XINPUT Constant for _CLKMODE: external clock/osc (XI pin)
+   XTAL1 Constant for _CLKMODE: external low-speed crystal
+   XTAL2 Constant for _CLKMODE: external med-speed crystal
+   XTAL3 Constant for _CLKMODE: external high-speed crystal
+   PLL1X Constant for _CLKMODE: external frequency times 1
+   PLL2X Constant for _CLKMODE: external frequency times 2
+   PLL4X Constant for _CLKMODE: external frequency times 4
+   PLL8X Constant for _CLKMODE: external frequency times 8
+   PLL16X Constant for _CLKMODE: external frequency times 16

# COG CONTROL

+   COGID* Current cog's ID (0–7)
+   COGNEW Start the next available cog
+   COGINIT* Start, or restart, a cog by ID
+   COGSTOP* Stop a cog by ID
+   REBOOT Reset the Propeller chip

# PROCESS CONTROL

+   LOCKNEW* Check out a new lock
+   LOCKRET* Release a lock
+   LOCKCLR* Clear a lock by ID
+   LOCKSET* Set a lock by ID
+   WAITCNT* Wait for system counter to reach a value
+   WAITPEQ* Wait for pin(s) to be equal to value
+   WAITPNE* Wait for pin(s) to be not equal to value
+   WAITVID* Wait for video sync and deliver next color/pixel group