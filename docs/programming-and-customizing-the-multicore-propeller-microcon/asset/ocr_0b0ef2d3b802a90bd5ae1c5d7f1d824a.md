| BYTE 1 | | BYTE 2-5 | | BYTE 6 |
|---|---|---|---|---|
| Command ID (8-bit) | MSB | 32-bit address (Big Endian format) | LSB | CRC (8-bit) |
| | | | | CRC not used after initial setup. |

# Figure 9-9 Format of SD card commands in SPI mode.

They are six bytes long and consist of the following parts:

+   - Byte 1 : 8-bit command ID
+   - Byte 2, 3, 4, 5 : 32-bit address
+   - Byte 6 : 8-bit CRC checksum

The 32-bit address must be formatted in _big-endian_ format—that is, high byte to low byte. This is the opposite of the Intel format, which is little-endian. Therefore, if you want to send $FF_AA_00_11 in big-endian, you would send $FF, followed by $AA, $00, and finally $11 to complete the address. Of course, the address word might not be important for the particular command; if not, always make it $00_00_00_00. Finally, the _CRC checksum byte_ (CRC stands for cyclic redundancy check) is a byte that you, the sender, must compute based on bytes 1..5. The SD card, after receiving bytes 1..5, compares the CRC you send to it, and it computes its own; if they are not the same, the SD card will return an error. Also, when the SD card receives a command, it sends back a response along with a CRC. You are free to inspect the CRC if you wish. After you send the six-byte command to the SD card, it always responds with a one-byte response. These response codes mean different things in different situations, but generally are used to catch errors. Figure 9-10 shows the bit encoding for the response codes.

# CRC CALCULATION

When the SD is in SPI mode, it doesn't require CRC bytes; therefore, the CRC bytes can be anything. However, before the SD card is in SPI mode, it does require that the CRC be correct. If you're interested in how CRC bytes are computed, try this link:

http://en.wikipedia.org/wiki/Cyclic_redundancy_check

**Note:** SD and MMC cards use the CRC-7 method.

The next question, of course, is what commands does the SD card support? Table 9-3 lists the complete command set for SD SPI mode.