The design and implementation of this project include the following steps:

+   1. Create a new USB project named DRAUSBHostDevice.
+   2. Initialize and configure the USB endpoint 1 as a device working in the IN mode.
+   3. Initialize and configure the USB endpoint 2 as a host working in the IN mode, too.
+   4. Initialize and configure the host and device related FIFOs.
+   5. Make the IN device to place 64 bytes data as a packet to the device transmit FIFO.
+   6. Transmit that 64 bytes packet to the host via the USB bus.
+   7. Enable the IN host to receive that 64-byte packet in the host receive FIFO.
+   8. Pick up the 64-byte packet from the host FIFO.

Both endpoints are working as dedicated host and device without OTG mode and external power being related. Since we can connect the USB0VBUS and USB0ID via the USB General-Purpose Control and Status (USBGPCS) register to the fixed levels internally, we do not need to use the PB1 and PB0 pins and can release them to work as GPIO pins.

The first part codes for this project are shown in Figure 9.32.

The second part codes for this project are shown in Figure 9.33.

```
///////////////////////////////////////////////////////////
// DRAUSBHostDevice.c - Main Application File for USB as a Host and a Device - Both IN Mode
///////////////////////////////////////////////////////////

#include <stdlib.h>
#include <stdbool.h>
#include "TM4C123GH6PM.h"
void USBDevice_Init(void);
void USBHost_Init(void);
uint32_t ui32Data, ui32DataSend(void);
uint32_t USBDevice_PutData(uint8_t *pui8Data, uint32_t ui32Size);
void USBHost_RecvData(uint8_t *pui8Data, uint32_t ui32Size);
int main(void)
{
    uint8_t i, SndData[64], RevData[64];
    for (i = 0; i < 64; i++) // initialize sending data array
        SndData[i] = i;
    SysCtl->RCGCUSB = 0x1; // enable the USB module
    SYSCTL->RCGCGPIO = 0x20; // enable GPIO Port F
    GPIOF->DIR = 0xF; // set PF3 - PF0 as output pins
    GPIOF->DEN = 0xF; // set PF3 - PF0 as digital function pins
    USBDevice_Init();
    USBHost_Init();
    while (USBDevice_PutData(SndData, 64);
        if (i == 0) { return 1; }
    ret = USBDevice_SendData();
    if (i == 0) { return 1; }
    USBHost_RecvData(RevData, 64); // start a session
    USBHost_RecvData(RevData, 64);
    while(1);
```

Figure 9.32. The first part codes for the project DRAUSBHostDevice.