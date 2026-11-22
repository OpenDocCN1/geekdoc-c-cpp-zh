# UDP ETHERNET CONTROL PROJECT

This project shows how the ETHERNET can be used in microcontroller based projects. In this project a Serial Ethernet Board (www.mikroe.com) is connected to the EasyPIC V7 development board.

The project uses the UDP method to establish Ethernet based communication between a PC and the microcontroller system.

The PC is the client and the microcontroller system is the server. The PC program is written using the Visual Studio, Visual Basic programming language (VB.NET). The PC sends a packet to the microcontroller system in the form of a UDP packet.

8 LEDs are connected to PORTD. The user interactively enters the LEDs to be turned ON using a GUI type window. This message is then passed to the microcontroller system via the UDP and then the required LEDs are turned ON by the microcontroller.

Port 10001 and IP address 192.168.1.15 are used in the project.

Author: Dogan Ibrahim
Date: October, 2013
File: MIKROC-UDP.C

```
// ************************************************************************/
// Ethernet NIC interface definitions
//
// Ethernet SPI Ethernet_Rst at RC0_bit;
sfbit SPI_Ethernet_CS at RC1_bit;
sfbit SPI_Ethernet_Rst_Direction at TRISC0_bit;
sfbit SPI_Ethernet_CS_Direction at TRISC1_bit;
//
// Define Serial Ethernet Board MAC Address, and IP address to be used for the communication
unsigned char MACaddr[6] = {0x00, 0x14, 0xA5, 0x76, 0x19, 0x3f};
unsigned char IPaddr[4] = {192,168,1,15};
unsigned char getRequest[10];
typedef struct
{
unsigned canCloseTCP:1;
unsigned lcdBroadcast:1;
}TethPktFlags;
//
// TCP routine. This is where the user request to toggle LED A or LED B are processed
//
//
unsigned int SPI_Ethernet_UserTCP(unsigned char *remoteHost,
unsigned int remotePort, unsigned int localPort,
unsigned int reqLength, TethPktFlags *flags)
```

Figure 7.121: mikroC Pro for PIC Program.