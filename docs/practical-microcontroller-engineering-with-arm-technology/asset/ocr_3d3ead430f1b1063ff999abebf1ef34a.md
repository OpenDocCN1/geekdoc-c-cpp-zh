+   c. Either concatenated or the used individually
+   d. Used individually

+   2. Before any GPTM block or timers can start their work, they must be initialized and configured properly. In order to do that, the timers must be first ___.
+   a. Enabled
+   b. Disabled
+   c. Either enabled or disabled
+   d. Clocked

+   3. In order to configure a 32/64-bit timer as a 32-bit timer, the GPTMCFG bit field in the GPTM Configuration register must be set to ___.
+   a. 0x0.
+   b. 0x1.
+   c. 0x2.
+   d. 0x4.

+   4. In order to use the GPTM Timer A as an Event Mode to detect rising edges of some evens, the bit field ___ in the ___ register must be set to ___.
+   a. TAEVENT, GPTMCFG, 0x0
+   b. TBEVENT, GPTMCTL, 0x0
+   c. TAEVENT, GPTMCTL, 0x0
+   d. TAEVENT, GPTMCFG, 0x1

+   5. After a timer related interrupt has been responded, inside the interrupt handler, that interrupt must be ___ by using the ___ register.
+   a. Enabled, GPTMIMR
+   b. Disabled, GPTMMIS
+   c. Set, GPTMRIS
+   d. Cleared, GPTMICR

+   6. To use the 16/32-bit Timer5A to measure the pulse width of a PWM signal via its CCP pin, the ___ pin should be configured as an alternate function pin.
+   a. GPIO PC0
+   b. GPIO PC1
+   c. GPIO PC2
+   d. GPIO PC3

+   7. If the input clock to the Timer0A is the 16-MHz system clock and the Timer0A works as a 24-bit counter, the maximum period to be measured is ___ ms.
+   a. 65.536
+   b. 65.535
+   c. 1048.575
+   d. 1048.576

+   8. If the INTEN bit in the Watchdog Timer Control (WDCTL) register is set, this is used to ___.
+   a. Enable the watchdog
+   b. Enable the Watchdog interrupts