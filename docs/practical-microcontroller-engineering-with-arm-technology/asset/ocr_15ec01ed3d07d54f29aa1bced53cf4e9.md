+   3. Include the following header files into this source file first:
+   * #include <stdio.h>
+   * #include <stdio.h>
+   4. In this project, we need to use two macros:
+   #define MEM_REGO 0x20000000
+   #define HIWREG(x) (*((volatile uint32_t *)(x)))

The first macro is the starting address of the bit-band region, and the second macro is a system definition to convert a constant to an address.

+   5. In this project we need to use one user-defined function, Mem_Addr(), to calculate the bit-band alias address. The declaration for this function is `uint32_t Mem_Addr(uint32_t addr, uint32_t bitnum);`
+   6. Place the int main(void) to start our main program.
+   7. Declare three unsigned 32-bit integer local variables, bit_alias, uiValue and uiAddr. The first value is used to accept and hold the returned calculated bit-alias address by calling the function Mem_Addr(). The second one works as a loop number and the third one variable uiAddr is the starting address of the bit-band region, which is 0x20000000. Assign the address to the variable uiAddr.
+   8. Declare two unsigned 32-bit integer data arrays, prData[32] and prAddr[32]. The first data array is used to hold and store 32-bit data values into the bit-band alias range, and the second data array is to hold and store 32-bit alias addresses.
+   9. Use a for() loop to repeatedly call the function Mem_Addr() to calculate 32 bit-band alias addresses, and store those addresses into the data array prAddr[]. Assign bit-band value 0x1 to each address, and also store each value into the data array prData[].
+   10. Use a while(1) loop to keep the project runs forever.
+   11. In the function Mem_Addr(), first create a local 32-bit unsigned integer variable bit_band.
+   12. Then put the equation `bit_band = 0x22000000 + ((addr & 0xFFFFFFF) << 5) + (bitnum << 2);` under that local variable.
+   13. Return the local variable bit_band.

# 6.3.5 Set Up the Environment to Build and Run the Project

No environment is needed to be set up for this project.

You need to set up a breakpoint at the code line that includes a while(1) loop. Now go to Project|Build target menu item to build the project.

# 6.3.6 Demonstrate Your Program

Perform the following operations to run your program and check the running results:

+   * Go to the Flash|Download menu item to download your program into the flash ROM.
+   * Go to the Debug|Start/Stop Debug Session to begin debugging your program. Click on the OK button on the 32-KB memory size limitation message box to continue.
+   * Then go to Debug|Run menu item to run your program.

As the project runs, it will stop at the breakpoint, the while(1) loop. Now open the Call Stack + Locals window, and expand the prData[] array. You can find that all