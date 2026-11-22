# Table 9.21. Bit value and its function for USB FIFO-related registers.

| Bit | Name | Reset | Function |
|---|---|---|---|
| \multicolumn{4}{c}{USB Transmit FIFO Start Address Register (USBTXFIFOADD) - OTG A/Host and OTG B/Device} |
| 15:9 | Reserved | 0x00 | Reserved. |
| 8:0 | ADDR | 0x00 | Transmit/Receive Start Address (Start address of the endpoint FIFO):
0x00: 0x1: 8: 0x2: 16: 0x3: 24: 0x4: 32: 0x5: 40: 0x6: 48: 0x7: 56: 0x8: 64
......
0xFF: 4095 |
| \multicolumn{4}{c}{USB Receive FIFO Start Address Register (USBRXFIFOADD) - OTG A/Host and OTG B/Device} |
| 15:9 | Reserved | 0x00 | Reserved. |
| 8:0 | ADDR | 0x00 | Transmit/Receive Start Address (Start address of the endpoint FIFO):
0x00: 0x1: 8: 0x2: 16: 0x3: 24: 0x4: 32: 0x5: 40: 0x6: 48: 0x7: 56: 0x8: 64
......
0xFF: 4095 |
| \multicolumn{4}{c}{USB Transmit Dynamic FIFO Sizing Register (USBTXFIFOSZ) - OTG A/Host and OTG B/Device} |
| 7:5 | Reserved | 0x00 | Reserved. |
| 4 | DPB | 0 | Double Packet Buffer Support:
0: Only single-packet buffering is supported.
1: Double-packet buffering is supported. |
| 3:0 | SIZE | 0x0 | Max Packet Size (Set this bit so the FIFO is also this size: if DPB = 1, the FIFO is twice this size):
0x0: 8: 0x1: 16: 0x2: 32: 0x3: 64: 0x4: 128: 0x5: 256: 0x6: 512: 0x7: 1024:
0x8: 2048: 0x9-0xF: Reserved. |
| \multicolumn{4}{c}{USB Receive Dynamic FIFO Sizing Register (USBRXFIFOSZ) - OTG A/Host and OTG B/Device} |
| 7:5 | Reserved | 0x00 | Reserved. |
| 4 | DPB | 0 | Double Packet Buffer Support:
0: Only single-packet buffering is supported.
1: Double-packet buffering is supported. |
| 3:0 | SIZE | 0x0 | Max Packet Size (Set this bit so the FIFO is also this size: if DPB = 1, the FIFO is twice this size):
0x0: 8: 0x1: 16: 0x2: 32: 0x3: 64: 0x4: 128: 0x5: 256: 0x6: 512: 0x7: 1024:
0x8: 2048: 0x9-0xF: Reserved. |

The USBTXFIFOSZ and the USBRXFIFOSZ are 8-bit registers and they allow the selected TX/RX endpoint FIFOs to be dynamically sized. The USBEPIX register is used to configure each transmit endpoint’s FIFO size.
The bit fields and functions of these registers are shown in Table 9.21.

# 9.4.6.5 USB-Interrupt-Related Registers

The registers in this group are used to control and manage the USB interrupts:

+   • USB Interrupt Enable Register (USBIE)
+   • USB Transmit Interrupt Enable Register (USBTXIE)
+   • USB Receive Interrupt Enable Register (USBRXIE)
+   • USB Transmit Interrupt Status Register (USBTXIS)
+   • USB Receive Interrupt Status Register (USBRXIS)
+   • USB General Interrupt Status Register (USBIS)

Figure 9.31 shows the bit fields of these registers. All registers in this group are paired
one is for the OTG A/Host and the other is for the OTG B/Device used.
The bit fields and functions of these registers are shown in Table 9.22.