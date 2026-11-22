# WEB BROWSER BASED ETHERNET CONTROL PROJECT

This project shows how the ETHERNET can be used in microcontroller based projects. In this project a Serial Ethernet Board (www.mikroe.com) is connected to the EasyPIC V7 development board.

The project uses the Web Browser method to establish Ethernet based communication between a PC and the microcontroller system.

The PC is the client and the microcontroller system is the server.

Two LEDs (LED A and LED B) are connected to the microcontroller system. These LEDs are toggled remotely by entering commands on the PC. The HTTP protocol is used in the project

Author: Dogan Ibrahim
Date: October, 2013
File: MIKROC-ETHER.C

```
/* *********************************************************************** */
const char HttpHeader[] = "HTTP/1.1 200 OK\nContent-type: ";
const char HTTPMimeTypeHTML[] = "text/html\n";
const char HTTPMimeTypeScript[] = "text/plain\n";
//
// Define the HTML page to be sent to the PC
//
char StrPage[] =
"<html><body>"
"<title>Easy PIC Web Server</title><table align=center width=500 \"
"<tr><td><input type="text" name="get" value="GET / HTTP/1.1\r\n\"
"<tr><td><input type="submit" value="Submit"></td></tr>"
"</table></form></body></html>";
//
// Ethernet NIC interface definitions
//
sfr sbit SPI_Ethernet_Rst at RC0_bit;
sfr sbit SPI_Ethernet_CS at RC1_bit;
sfr sbit SPI_Ethernet_Rst_Direction at TRISC0_bit;
sfr sbit SPI_Ethernet_CS_Direction at TRISC1_bit;
//
// Define Serial Ethernet Board MAC Address, and IP address to be used for the communication
//
unsigned char MACAddr[] = {0x00, 0x14, 0xA5, 0x76, 0x19, 0x3F};
unsigned char IPAddr[] = {192, 168, 1, 15};
typedef struct
```

Figure 7.116: Program Listing of the Project.