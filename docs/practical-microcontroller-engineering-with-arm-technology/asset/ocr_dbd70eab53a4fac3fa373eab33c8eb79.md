+   7. Set GPIO Port D PD3~PD0 as digital pins.
+   8. Enable PA5~PA2 are level-triggered interrupt by assigning GPIOA→IS register with 0x3C.
+   9. Disable PA5~PA2 IBE function by clearing the GPIOA→IBE register.
+   10. Enable PA5~PA2 as HIGH level/Rising edge triggered pins by configuring GPIOA→IEV register.
+   11. Clear any previous interrupts for PA5~PA2 pins by configuring GPIOA→ICR register.
+   12. Enable or unmask interrupts for PA5~PA2 pins by configuring the GPIOA→IM register.
+   13. Set the interrupt priority level as 3 for PA5~PA2 pins by using the NVIC interrupt priority control register, NVIC→IP[0] = 0x60.
+   14. Enable the interrupt IRQ0 by configuring the NVIC interrupt enable register, NVIC→ISER[0] = 0x01.
+   15. Use the __enable_irq() function to globally enable all maskable interrupts.

Next let's code for the interrupt handler GPIOA_Handler() to respond to any key-press interrupt.

+   1. Create a constant char array, const char row_select[] = {0x01, 0x02, 0x04, 0x08}; and each element in this array works as a row number for the scanning purpose.
+   2. A for() loop is used to scan all rows starting form row0 (row = 0) until row3 (row < 4).
+   3. Inside the for() loop, first all rows are disabled by ANDing and assigning (&=) an inverse of 0xF to the GP1OD→DIR register.
+   4. Then enable only one row by ORing and assigning (|=) GPIOA→DIR register with the select array row_select[row].
+   5. Set that selected row to High by ORing and assigning 0x0F to the GPIOA→DATA register.
+   6. Call the Delay(2000) function to wait for the row and column signals stable.
+   7. Read all columns back by ANDing the GPIOA→DATA with 0x3C since only PA5~PA2 four pins are connected to four columns in the keypad, and assign this reading result to the col variable.
+   8. Use the if() block to check whether the col is 0 or not. If a key is pressed, the read back value stored in the col variable should not be 0. In that case, the for() loop is broken and a key has been pressed and we need to identify and display that key.
+   9. Disable all rows by ANDing and assigning (&=) an inverse of 0xF to the GPIO Port D DIR register to give all rows a release time.
+   10. Use if() selection structure to check which column has been affected due to a pressed key. As we know, if a key is pressed, the corresponding column is set to High. For example, if the column (col) is 0x04, a key in the column 0 is pressed and the key number is row * 4 + 1. Similarly, if the col = 0x08, a key in the column 1 is pressed and the key number should be row * 4 + 2. Assign each key number to the GPIO Port B to display each of them on the corresponding LED (GPIOB→DATA).
+   11. Before exiting the interrupt handler, clear the current key-pressing interrupt by writing 1 to the GPIO Port A ICR register to enable the future interrupt to be occurred. An easy and safe way to do this is to clear all GPIO Port A pins by assigning GPIOA→ICR to 0x3C.

For the time delay function Delay(int n), it is very easy. Just use a for() loop to repeat n time blank loops without doing anything.