```
BEGIN
Define CS port pin and direction
Define file open argument definitions
Configure PORTC as digital
Initialize SPI bus
Initialize Mmc_FAT library
Create new file (if it does not exist)
Position the cursor at the beginning for writing
Write text "This is a MMCFILE.TXT" to the file
Write "This is the added data..." to the file
Close the file
END
```

Figure 7.74: Project PDL.

According to the SD card specifications, when the card is operating with a supply voltage of VDD = 3.3 V, the input–output pin voltage levels are as follows:

+   - Minimum produced output HIGH voltage, VOH = 2.475 V,
+   - Maximum produced output LOW voltage, VOL = 0.4125 V,
+   - Minimum required input HIGH voltage, VIH = 2.0625,
+   - Maximum input HIGH voltage, VIH = 3.6 V,
+   - Maximum required input LOW voltage, VIL = 0.825 V.

Although the output produced by the card (2.475 V) is sufficient to drive the input port of a PIC microcontroller, the logic HIGH output of the microcontroller (about 4.3 V) is too high for the SD card inputs (maximum 3.6 V). As a result of this, a potential divider is setup at the three inputs of the SD card using 2.2 and 3.3 K resistors. Thus, the maximum voltage at the inputs of the SD card is limited to about 2.5 V:

SD card input voltage = 4.3 V × 3.3 K/(2.2 K + 3.3 K) = 2.48 V

The microcontroller is powered from a 5-V supply, which is obtained using a 7805 type 5-V regulator with a 9-V input. The 2.7- to –3.6-V supply required by the SD card is obtained using a MC33269DT-3.3 type regulator with a 3.3-V output, and is driven from the 5-V input voltage.

# Project PDL

The project PDL is shown in Figure 7.74.

# Project Program

*mikroC Pro for PIC*

The program listing of the project is given in Figure 7.75 (MIKROC-SD1.C). mikroC Pro for PIC language provides an extensive set of library functions to read and write data to